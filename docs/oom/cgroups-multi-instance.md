# Containing one instance's memory with systemd cgroups

## Question

On a host with multiple PostgreSQL instances, each running as its own
systemd service, one instance can exhaust memory for all of them, for
example with all `max_connections` in use running complex queries with a
high `work_mem` set in the session. Can systemd cgroups safely limit this?

## Context

- Each instance runs as a separate systemd unit. The examples use Patroni
  (`patroni@<instance>.service`), but the same applies to any unit that
  starts PostgreSQL, such as `postgresql@<instance>.service`. Patroni
  starts PostgreSQL as a child process, so both run in the same cgroup.
- The host uses `vm.overcommit_memory=2`
  ([overcommit-on-vms.md](overcommit-on-vms.md)).
- The configuration below assumes **cgroup v2**
  (`stat -fc %T /sys/fs/cgroup` returns `cgroup2fs`).

## Answer

Partly. Cgroups can safely protect the **other** instances. They can't
make it safe for the instance that hits its limit.

- Global `vm.overcommit_memory=2` makes `malloc()` fail cleanly: the
  backend reports "out of memory" and nothing gets killed.
- A cgroup limit (`MemoryMax=`) doesn't make `malloc()` fail. When pages
  beyond the limit are actually used, the kernel runs the OOM killer
  **inside that cgroup**. One backend gets SIGKILL, and the postmaster
  ends all connections of **that instance** and runs crash recovery.

There is no per-cgroup equivalent of `overcommit_memory=2` in the kernel.
So a cgroup limit turns "the whole host is in trouble" into "this instance
crashes and recovers". That's containment, not graceful degradation, but
it's better than one instance taking down all the others.

A safe multi-instance setup therefore has three layers:

| Layer | What it does | How |
|---|---|---|
| PostgreSQL parameters and connection pooling | Keep each instance within its budget in normal operation | `work_mem`, parallelism, `maintenance_work_mem`, active backends |
| cgroups per instance | Contain an instance that goes over its budget anyway | `MemoryLow`, `MemoryMax`, `OOMPolicy`, OOM score split |
| Host settings | Protect the host as a whole | huge pages, `vm.overcommit_memory=2`, a slice for all instances |

## Reference configuration

### Example host

The example uses a host with **128 GB RAM, no swap**, running three
instances of different sizes. Replace the numbers with your own; the
reasoning stays the same.

| | `a` | `b` | `c` | Total |
|---|---|---|---|---|
| `shared_buffers` | 16 GB | 8 GB | 4 GB | 28 GB |
| Shared memory in 2 MB huge pages (from PostgreSQL, see step 1) | 8,400 | 4,250 | 2,150 | 14,800 |
| `MemoryLow` (guaranteed private memory + page cache) | 20G | 12G | 6G | 38G |
| `MemoryMax` (backstop for private memory + page cache) | 48G | 32G | 20G | 100G |

Memory on the host is divided like this:

```
  128   GB  RAM
-  29.3 GB  huge pages for shared memory (15,000 x 2 MB, incl. margin)
-   8   GB  reserve for kernel memory, OS services and a minimal page cache
= ~90   GB  for private memory and page cache of all instances
```

- The sum of `MemoryLow` (38G) must fit comfortably in those 90 GB: it's
  what each instance keeps when all of them are busy.
- The sum of `MemoryMax` (100G) may be higher than 90 GB: it's the room
  instances can borrow from each other when the others are quiet.
- A slice over all instances caps their combined use, so the OS reserve
  stays available (step 4).

### Step 1: calculate the huge pages

Shared memory is more than `shared_buffers`: it also depends on
`max_connections`, `max_worker_processes`, `max_wal_senders`,
`max_prepared_transactions`, `max_locks_per_transaction`, `wal_buffers`
and extensions. Don't calculate it yourself. On PostgreSQL 15+, ask
PostgreSQL:

```bash
# Running instance (reflects the parameters it was started with)
psql -p 5433 -Atc "SHOW shared_memory_size_in_huge_pages"

# Stopped instance, or new parameters: -C only works on a stopped data directory
postgres -D "$PGDATA" -C shared_memory_size_in_huge_pages

# New instance, or a running one with changed parameters: use a throwaway data directory
tmp=$(mktemp -d)
initdb -D "$tmp" >/dev/null
postgres -D "$tmp" -C shared_memory_size_in_huge_pages \
  -c shared_buffers=16GB -c max_connections=300 -c max_worker_processes=16
rm -rf "$tmp"
```

Add the values of all instances on the host, add a margin of 1–2%, and
round up: 14,800 becomes `vm.nr_hugepages = 15000` in the example.

Recalculate whenever a parameter that affects shared memory changes, and
**before** restarting: with `huge_pages = on`, PostgreSQL refuses to start
when there aren't enough free huge pages.

### Step 2: host settings

```ini
# /etc/sysctl.d/30-postgresql.conf
vm.nr_hugepages = 15000

# Strict commit accounting; the limit is set absolutely (overcommit_ratio is then ignored):
# 128 GB RAM - 29.3 GB huge pages - 8 GB reserve = ~90 GB = 94371840 kB
vm.overcommit_memory = 2
vm.overcommit_kbytes = 94371840
```

```ini
# /etc/tmpfiles.d/thp.conf: transparent huge pages off (they cause latency spikes)
w /sys/kernel/mm/transparent_hugepage/enabled - - - - never
w /sys/kernel/mm/transparent_hugepage/defrag  - - - - never
```

- Apply with `sysctl --system` and `systemd-tmpfiles --create`, then check
  `HugePages_Total` in `/proc/meminfo`. On a running host, memory
  fragmentation can mean the kernel allocates fewer huge pages than
  requested; a reboot fixes that. Alternatively, reserve them at boot with
  `hugepages=15000` on the kernel command line.
- Huge pages aren't part of `Committed_AS`, so the commit limit must leave
  them out. With `overcommit_ratio` instead of `overcommit_kbytes`, the
  kernel subtracts them itself.
- `Committed_AS` counts reserved, not used, memory. Check it under normal
  load before enabling mode 2: some agents (Java, Python) reserve much
  more than they use.
- Make sure `systemd-oomd` is disabled or ignores the PostgreSQL units
  ([overcommit-on-vms.md](overcommit-on-vms.md)).

### Step 3: PostgreSQL parameters per instance

```ini
huge_pages = on        # fail at startup instead of silently running without huge pages
```

Then keep the instance within its budget in normal operation. A rough
worst case for private memory:

```
active backends x sort/hash nodes per query x work_mem x hash_mem_multiplier x (1 + parallel workers)
+ max_connections x ~10-20 MB per backend
+ autovacuum_max_workers x maintenance_work_mem (or autovacuum_work_mem)
```

For instance `a` (budget `MemoryMax=48G`):

| Parameter | Value | Why |
|---|---|---|
| `max_connections` | 300 | Mostly idle client connections |
| Active backends | 50 | Limited by the connection pooler (PgBouncer `max_db_connections`, or pool sizes) |
| `work_mem` | 32MB | |
| `hash_mem_multiplier` | 2.0 | Default since PostgreSQL 15 |
| `max_parallel_workers_per_gather` | 2 | Every worker can use `work_mem` again |
| `maintenance_work_mem` | 1GB | |
| `autovacuum_max_workers` | 3 | |

```
50 x 3 x 32 MB x 2 x (1 + 2)  = ~28.8 GB   queries
300 x ~15 MB                  = ~4.5 GB    per-backend overhead
3 x 1 GB                      = 3 GB       autovacuum
                              = ~36 GB     well within 48G, leaving room for page cache
```

`work_mem` can be raised per session (`SET work_mem`), and PostgreSQL has
no way to enforce a maximum: `ALTER ROLE ... SET work_mem` only sets a
default. Limiting the **number of active backends** is therefore the most
effective control; the cgroup is the backstop for what's left.

### Step 4: a slice for all instances

```ini
# /etc/systemd/system/postgres.slice
[Unit]
Description=PostgreSQL instances

[Slice]
MemoryAccounting=yes
# All instances together: private memory + page cache (huge pages aren't charged)
MemoryMax=90G
```

The slice caps the instances together, so the OS, the log shipper and
monitoring agents keep their reserve even when all instances are busy.

### Step 5: settings for all instances

A drop-in for the template unit applies to every instance:

```ini
# /etc/systemd/system/patroni@.service.d/10-memory.conf
[Service]
Slice=postgres.slice
MemoryAccounting=yes
MemorySwapMax=0

# Don't stop the whole unit when one backend is OOM-killed
OOMPolicy=continue

# Make sure a backend is the victim, not the postmaster or Patroni
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0

# Keep systemd-oomd away from this unit
ManagedOOMPreference=omit
```

- **`OOMPolicy=continue`** is the most important line. systemd's default
  is `stop`: if the kernel OOM-kills **any** process in the unit, systemd
  stops the whole unit. Here that means Patroni stops and a failover
  follows. With `continue`, only the backend dies and the postmaster
  recovers the instance.
- **`OOMScoreAdjust=-1000` with the `PG_OOM_ADJUST_*` variables:** systemd
  sets -1000 on Patroni and the postmaster inherits it. Backends set
  themselves back to 0. Inside the cgroup, the OOM killer then picks the
  largest backend, usually the session with the large `work_mem` query.
  Check that Patroni passes the unit's environment on to PostgreSQL (see
  the checks below).
- **`MemorySwapMax=0`** stops one instance from slowing down the whole
  host by swapping.

### Step 6: settings per instance

```ini
# /etc/systemd/system/patroni@a.service.d/20-memory.conf
[Service]
MemoryLow=20G
MemoryMax=48G
```

```ini
# /etc/systemd/system/patroni@b.service.d/20-memory.conf
[Service]
MemoryLow=12G
MemoryMax=32G
```

```ini
# /etc/systemd/system/patroni@c.service.d/20-memory.conf
[Service]
MemoryLow=6G
MemoryMax=20G
```

- **`MemoryLow=`** protects each instance's memory against reclaim caused
  by the others. It's softer than a hard split, so idle instances can
  still lend memory.
- **`MemoryMax=`** is the backstop: above it, the kernel OOM-kills inside
  this instance only.
- No `MemoryHigh=`: see pitfall 3.

### Step 7: apply

```bash
systemctl daemon-reload

# Memory limits can be changed on a running unit
systemctl set-property patroni@a.service MemoryLow=20G MemoryMax=48G

# Slice=, OOMScoreAdjust= and Environment= only take effect after a restart of the
# unit (and so of PostgreSQL): do it as a planned, rolling switchover per instance
```

The huge pages, `huge_pages = on` and the commit limit also need a
restart (of PostgreSQL, and possibly the host for the huge pages), so
plan them together.

### Step 8: check

```bash
# Unit settings
systemctl show patroni@a.service -p Slice -p MemoryLow -p MemoryMax \
  -p MemorySwapMax -p OOMPolicy -p OOMScoreAdjust

# cgroup values and OOM events
cg=/sys/fs/cgroup/postgres.slice/patroni@a.service
cat $cg/memory.low $cg/memory.max $cg/memory.current
cat $cg/memory.events          # oom, oom_kill

# Postmaster -1000, backends 0
pm=$(head -1 "$PGDATA/postmaster.pid")
cat /proc/$pm/oom_score_adj
for p in $(pgrep -P $pm); do echo "$p $(cat /proc/$p/oom_score_adj)"; done

# Huge pages
grep -E 'HugePages_(Total|Free|Rsvd)|PageTables' /proc/meminfo
psql -p 5433 -Atc "SHOW huge_pages_status"     # PostgreSQL 17+: on

# Commit limit
grep -E 'CommitLimit|Committed_AS' /proc/meminfo
```

### Step 9: test on a test host

Force an OOM kill in one instance and check that it stays contained:

```bash
# Temporarily lower the limit of instance c (--runtime: gone after a reboot)
systemctl set-property --runtime patroni@c.service MemoryMax=2G

# A sort that stays in memory because of a large work_mem
psql -p 5435 -c "SET work_mem = '4GB';
  SELECT count(*) FROM (SELECT md5(g::text) AS m FROM generate_series(1, 50000000) g ORDER BY m) s;"

# Restore the limit
systemctl set-property --runtime patroni@c.service MemoryMax=20G
```

Expected result:

- The session is terminated, and the PostgreSQL log of `c` shows a server
  process "terminated by signal 9" followed by crash recovery.
- `memory.events` of `c` shows `oom_kill` increased by one.
- `systemctl is-active patroni@c.service` is still `active`, and Patroni
  doesn't fail over (check the Patroni log for what it does after the
  crash).
- Instances `a` and `b` are unaffected.

## Pitfalls

1. **Huge pages aren't part of `MemoryMax`.** They are charged to the
   hugetlb controller, not the memory controller. With `shared_buffers` in
   huge pages, `MemoryMax` only covers private memory and page cache,
   which is easier to size. **Without** huge pages, `shared_buffers` counts
   toward the limit, and the instance that first touches a page is
   charged for it.
2. **Page cache counts toward the limit.** The cgroup reclaims its own
   cache before it OOM-kills, so cache alone won't cause a kill. But a
   tight limit makes that instance's cache smaller and its IO higher.
3. **Be careful with `MemoryHigh=`.** It throttles instead of killing,
   but the throttling applies to **every process in the unit**, including
   Patroni. If Patroni stalls longer than the DCS TTL, it loses the leader
   key and a failover follows anyway. Keep it just below `MemoryMax`, or
   leave it out and rely on monitoring.
4. **Patroni and PostgreSQL share one cgroup.** Separating them takes
   `Delegate=` and sub-cgroups. It's possible, but more complex. With the
   -1000/0 split above it's usually good enough.
5. **What Patroni does after a crash.** Depending on version and
   configuration (`restart_after_crash`), Patroni restarts the instance
   locally or treats the crash as a failure. Test this (step 9).
6. **Keep the global `overcommit_memory=2`.** It protects the host as a
   whole; the cgroups divide memory between instances.
7. **Sizing PostgreSQL from the host's total memory.** Rules of thumb such
   as "`shared_buffers` = 25% of RAM" or "`effective_cache_size` = 75% of
   RAM" are meant for one instance per host. With several instances, apply
   them to each instance's budget, not to the host's RAM.

## Monitoring

Per instance, under `/sys/fs/cgroup/postgres.slice/patroni@<instance>.service/`:

- `memory.current` against `memory.max`: alert at around 80%.
- `memory.events`: alert on any increase of `oom_kill`.
- `memory.stat`: `anon` (private memory) against `file` (page cache)
  shows whether an instance is short on memory or just caching.
- `memory.pressure` (PSI): sustained pressure means the instance is
  reclaiming hard and getting slower before it hits the limit.

Per host: `Committed_AS` against `CommitLimit`, `HugePages_Free`,
`PageTables`, and OOM messages in the kernel log.

In PostgreSQL, `pg_log_backend_memory_contexts(pid)` (PostgreSQL 14+)
writes the memory use of a backend to the log, and on PostgreSQL 17+
`SHOW huge_pages_status` confirms huge pages are in use.

## When this isn't enough

Cgroups share one kernel, one page cache and one commit limit between all
instances. If an instance must be fully isolated (strict performance
guarantees, or different owners with different risk profiles), run it on
its own VM. On Kubernetes, the same cgroup mechanics apply per pod; see
the article in the references for the differences.

## Recommendation

1. Use huge pages for `shared_buffers`, calculated with
   `shared_memory_size_in_huge_pages`, and `huge_pages = on`.
2. Set `vm.overcommit_memory=2` with a commit limit that leaves out huge
   pages and a reserve for the kernel.
3. Give each instance a memory budget, and size its PostgreSQL parameters
   and active backends to fit it.
4. Put all instances in one slice with a `MemoryMax`, and give each
   instance `MemoryLow`, `MemoryMax`, `MemorySwapMax=0`,
   `OOMPolicy=continue` and the -1000/0 OOM score split.
5. Leave out `MemoryHigh`, or keep it just below `MemoryMax`.
6. Monitor `memory.events` and `memory.current` per instance, and test
   the containment on a test host before relying on it.

## References

- Linux kernel, cgroup v2 memory controller:
  <https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html#memory>
- Linux kernel, huge pages:
  <https://www.kernel.org/doc/html/latest/admin-guide/mm/hugetlbpage.html>
- Linux kernel, overcommit accounting:
  <https://www.kernel.org/doc/html/latest/mm/overcommit-accounting.html>
- systemd, resource control (`MemoryLow=`, `MemoryMax=`, `ManagedOOM*`):
  <https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html>
- systemd, `OOMPolicy=` and `OOMScoreAdjust=`:
  <https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html>
- PostgreSQL, Linux huge pages:
  <https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-HUGE-PAGES>
- PostgreSQL, Linux memory overcommit (`PG_OOM_ADJUST_FILE`):
  <https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT>
- PostgreSQL, `shared_memory_size_in_huge_pages` and `huge_pages_status`:
  <https://www.postgresql.org/docs/current/runtime-config-preset.html>
- Joe Conway, The Linux Assassin:
  <https://www.crunchydata.com/blog/deep-postgresql-thoughts-the-linux-assassin>
