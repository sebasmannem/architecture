# OOM kills on VMs despite `vm.overcommit_memory=2`

## Question

The usual advice for PostgreSQL is to set `vm.overcommit_memory=2`, so
the OOM killer never runs. Can PostgreSQL on a VM still get OOM-killed
with that setting?

## Context

- Background: Joe Conway, [Deep PostgreSQL Thoughts: The Linux
  Assassin](https://www.crunchydata.com/blog/deep-postgresql-thoughts-the-linux-assassin)
  (Crunchy Data, February 2021). It explains why an OOM kill hurts
  PostgreSQL and why the advice breaks down on Kubernetes. This page
  covers the VM side.
- Why an OOM kill hurts: if a backend is killed, the postmaster assumes
  shared memory may be corrupt. It ends **all** connections, runs crash
  recovery and resets the statistics, which also affects autovacuum. If
  the postmaster or Patroni is killed, the result is a failover, and with
  asynchronous replication committed transactions can be lost.
- PostgreSQL runs on VMs with Patroni, started as systemd services.

## Answer

Yes. With mode 2, the kernel refuses an allocation when `Committed_AS`
would exceed `CommitLimit`, and PostgreSQL reports "out of memory"
instead of being killed. But that accounting only covers memory that
processes reserve. Everything below falls outside it.

### 1. Kernel memory isn't part of the commit limit

`Committed_AS` counts process memory (heap, private writable mappings,
shared memory segments). It doesn't count kernel allocations: page
tables, slab (dentries, inodes), socket buffers. If those use up RAM, the
OOM killer runs anyway.

The PostgreSQL case to watch is **page tables**. With `shared_buffers` on
4 kB pages, every backend that touches shared memory builds its own page
tables for it. 64 GB of shared buffers can mean up to about 128 MB of page
tables per backend, so a few hundred connections can use tens of GB that
the commit limit never sees. **Huge pages** (`huge_pages=on`) fix this.

### 2. A badly chosen `overcommit_ratio` or `overcommit_kbytes`

```
CommitLimit = swap + (RAM - huge pages) * overcommit_ratio / 100
```

The default ratio of 50 is usually too low on a VM without swap, so it
gets raised. Raised to around 100 or more, the commit limit gets close to
or above physical RAM. RAM then runs out before the commit limit is
reached, and the OOM killer is back. Leave room for kernel memory and
page cache.

### 3. A cgroup limit in systemd

Mode 2 is a global setting. A cgroup limit works independently of it: if
the Patroni or PostgreSQL unit (or its slice) has `MemoryMax=`, exceeding
it triggers an OOM kill inside that cgroup, just like on Kubernetes. See
[cgroups-multi-instance.md](cgroups-multi-instance.md).

### 4. systemd-oomd

Some distributions (recent Ubuntu and Fedora) enable `systemd-oomd` by
default. It acts on memory pressure (PSI) and swap usage, ignores the
overcommit setting, and kills a **whole cgroup**, which can be the whole
Patroni unit.

### 5. Ballooning and hypervisor overcommit

With a balloon driver (VMware, virtio-balloon), the hypervisor reclaims
memory by letting a driver in the guest allocate it. `MemTotal`, and so
`CommitLimit`, usually stays the same while the RAM actually available
shrinks. The commit accounting then promises memory that isn't there.

### 6. tmpfs

Files in `/dev/shm`, and in `/tmp` or `/run` if those are tmpfs, use RAM.
How strictly mode 2 accounts for them isn't verified here, so don't rely
on it, and keep their size in check.

### Side effect of mode 2 itself

When the commit limit is reached, **every** process gets ENOMEM, not only
PostgreSQL. That includes Patroni, the log shipper and monitoring agents.
If Patroni crashes or can't renew its leader key, the result is a failover
even though the OOM killer never ran.

## Checks

```
grep -E 'CommitLimit|Committed_AS|PageTables|Slab|HugePages_(Total|Free)' /proc/meminfo
sysctl vm.overcommit_memory vm.overcommit_ratio vm.overcommit_kbytes
systemctl show patroni -p MemoryMax -p MemoryHigh
systemctl is-active systemd-oomd
journalctl -k | grep -iE 'out of memory|oom-kill|oom_reaper'
```

## Recommendation

1. Keep `vm.overcommit_memory=2` as the baseline.
2. Use huge pages for `shared_buffers`.
3. Choose `overcommit_ratio` (or `overcommit_kbytes`) so that
   `CommitLimit` stays well below physical RAM minus huge pages.
4. Check that no unit has an unintended `MemoryMax=`, and that
   `systemd-oomd` is disabled or excludes PostgreSQL units.
5. Use a memory reservation or disable ballooning for database VMs.
6. Alert on `Committed_AS` approaching `CommitLimit`, on `PageTables`
   growth and on OOM events in the kernel log.

## References

- Joe Conway, The Linux Assassin:
  <https://www.crunchydata.com/blog/deep-postgresql-thoughts-the-linux-assassin>
- PostgreSQL, Linux memory overcommit:
  <https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT>
- PostgreSQL, Linux huge pages:
  <https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-HUGE-PAGES>
- Linux kernel, overcommit accounting:
  <https://www.kernel.org/doc/html/latest/mm/overcommit-accounting.html>
- systemd-oomd: <https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html>
