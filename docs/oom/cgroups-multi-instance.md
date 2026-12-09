# Containing one instance's memory with systemd cgroups

## Question

On a host with multiple PostgreSQL instances, each running as its own
systemd service, one instance can exhaust memory for all of them, for
example with all `max_connections` in use running complex queries with a
high `work_mem` set in the session. Can systemd cgroups safely limit this?

## Context

- Each instance runs under Patroni as a separate systemd unit, for
  example `patroni@<instance>.service`. Patroni starts PostgreSQL as a
  child process, so both run in the same cgroup.
- The host uses `vm.overcommit_memory=2`
  ([overcommit-on-vms.md](overcommit-on-vms.md)).
- The configuration below assumes **cgroup v2**.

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

### Configuration

A drop-in per instance:

```ini
# /etc/systemd/system/patroni@<instance>.service.d/memory.conf
[Service]
MemoryAccounting=yes

# Protection: memory this instance keeps under pressure from its neighbours
MemoryLow=8G

# Backstop: above this the kernel OOM-kills inside this instance only
MemoryMax=24G
MemorySwapMax=0

# Make sure a backend is the victim, not the postmaster or Patroni
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0

# Don't stop the whole unit when one backend is OOM-killed
OOMPolicy=continue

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
- **`MemoryLow=`** protects each instance's memory against reclaim caused
  by the others. It's softer than a hard split, so idle instances can
  still lend memory.
- **`MemorySwapMax=0`** stops one instance from slowing down the whole
  host by swapping.

### Pitfalls

1. **Huge pages aren't part of `MemoryMax`.** They are charged to the
   hugetlb controller, not the memory controller. With `shared_buffers` in
   huge pages, `MemoryMax` only covers private memory (`work_mem`,
   `maintenance_work_mem`, caches) plus page cache, which is easier to
   size. Without huge pages, `shared_buffers` counts toward the limit.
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
   locally or treats the crash as a failure. Test this.
6. **Keep the global `overcommit_memory=2`.** It protects the host as a
   whole; the cgroups divide memory between instances.

### Reduce the problem on the PostgreSQL side

The cgroup is the backstop. The real fix is limiting how much an instance
can ask for:

- **`SET work_mem` can't be blocked.** It's a user-settable parameter, and
  `GRANT SET ON PARAMETER` (PostgreSQL 15+) only applies to
  superuser-only parameters. `ALTER ROLE/DATABASE ... SET work_mem` gives
  a sensible default but doesn't enforce a maximum. Enforcing one needs a
  small extension, for example with a GUC check hook.
- **The worst case is unbounded:** sessions × plan nodes × `work_mem` ×
  `hash_mem_multiplier` × (1 + parallel workers). Limit the multipliers
  instead: fewer **active** backends through PgBouncer pool sizes and
  `CONNECTION LIMIT` per role or database, a moderate
  `max_parallel_workers_per_gather`, and `statement_timeout` for app
  roles.

### Monitoring

- Per instance, alert on `memory.current` against `memory.max` and on the
  `oom_kill` counter in `memory.events`, under
  `/sys/fs/cgroup/system.slice/patroni@<instance>.service/`.
- `pg_log_backend_memory_contexts()` (PostgreSQL 14+) shows where a
  backend uses its memory.

### Sizing

- `MemoryMax` per instance: `shared_buffers` (if not in huge pages) +
  about 10–20 MB base per active backend + the `work_mem` budget you
  accept + margin for page cache.
- The sum of all `MemoryLow` values must fit comfortably in RAM minus huge
  pages minus the OS. The sum of all `MemoryMax` values can be higher;
  that's the memory instances share.

## Recommendation

1. Give each instance a drop-in with `MemoryLow`, `MemoryMax`,
   `MemorySwapMax=0`, `OOMPolicy=continue` and the -1000/0 OOM score split.
2. Use huge pages for `shared_buffers` and size `MemoryMax` for private
   memory and page cache.
3. Leave out `MemoryHigh`, or keep it just below `MemoryMax`.
4. Limit active backends and parallelism per instance, and set per-role
   defaults for `work_mem`.
5. Test on a test host: force a cgroup OOM in one instance, and check that
   only that instance recovers, Patroni doesn't fail over unexpectedly and
   the other instances are unaffected.

## References

- Linux kernel, cgroup v2 memory controller:
  <https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html#memory>
- systemd, resource control (`MemoryLow=`, `MemoryMax=`, `ManagedOOM*`):
  <https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html>
- systemd, `OOMPolicy=` and `OOMScoreAdjust=`:
  <https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html>
- PostgreSQL, Linux memory overcommit (`PG_OOM_ADJUST_FILE`):
  <https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT>
- Joe Conway, The Linux Assassin:
  <https://www.crunchydata.com/blog/deep-postgresql-thoughts-the-linux-assassin>
