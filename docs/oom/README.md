# OOM

Architectural questions about memory exhaustion and the Linux OOM killer
for PostgreSQL.

## Context

- PostgreSQL runs on VMs managed by **Patroni**, as systemd services, with
  a migration to **CloudNativePG** planned.
- Some hosts run **multiple PostgreSQL instances**, each as its own
  systemd service.
- Starting point: Joe Conway, [Deep PostgreSQL Thoughts: The Linux
  Assassin](https://www.crunchydata.com/blog/deep-postgresql-thoughts-the-linux-assassin)
  (2021).

## Questions

| # | Question | Answer |
|---|---|---|
| 1 | Can PostgreSQL on a VM still get OOM-killed with `vm.overcommit_memory=2`? | [overcommit-on-vms.md](overcommit-on-vms.md) |
| 2 | Can systemd cgroups safely stop one instance from exhausting memory for the others on a shared host? | [cgroups-multi-instance.md](cgroups-multi-instance.md) |

## Key conclusions

1. **`vm.overcommit_memory=2` is necessary but not enough.** Kernel memory
   (notably page tables without huge pages), a too-high
   `overcommit_ratio`, cgroup limits, systemd-oomd and ballooning can all
   still lead to OOM kills. When the commit limit is reached, Patroni gets
   ENOMEM too. ([overcommit-on-vms.md](overcommit-on-vms.md))
2. **Cgroups contain an instance, they don't make it safe.** A cgroup
   limit causes an OOM kill and crash recovery inside that instance, not
   a clean "out of memory" error. With `OOMPolicy=continue`, the -1000/0
   OOM score split, `MemoryLow` and huge pages, the other instances are
   protected. Limiting active backends and parallelism is the real fix.
   The page includes a reference configuration for a multi-instance host:
   huge pages calculated with `shared_memory_size_in_huge_pages`, a commit
   limit, a slice for all instances, drop-ins per instance, a memory
   budget per instance, and a test procedure.
   ([cgroups-multi-instance.md](cgroups-multi-instance.md))

## Open points

- PostgreSQL and Patroni versions in use.
- Whether the hosts run cgroup v2, and whether `systemd-oomd` is active.
