# Principles

Working agreements for a DBA team moving to a GitOps platform
(Kubernetes, CloudNativePG, Helm, Kustomize, ArgoCD).

## Context

- The team uses Ansible and git, but much work is still done by hand,
  with little CI/CD and no end-to-end testing.
- The new platform is driven by git and pipelines, which raises recurring
  discussions about repo layout, overlays, versioning and CI/CD for charts
  and images.

## Questions

| # | Question | Answer |
|---|---|---|
| 1 | Which developer principles do we work by? | [developer-principles.md](developer-principles.md) |

## Key conclusions

1. **Ten principles** settle recurring discussions: everything is code,
   git is the source of truth, every change is a pull request, one
   artifact per repo, a version is a git tag, build once and promote,
   test everything, let the pipeline release, upstream first, and small
   steps without blame. ([developer-principles.md](developer-principles.md))
