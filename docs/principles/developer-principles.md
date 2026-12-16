# Developer principles

> We are database engineers who ship software. Our databases are run by
> code, tested by pipelines and changed through pull requests. That is
> how we make PostgreSQL boring in production, and our own work more fun.

## Why these principles

We are moving to a platform built on Kubernetes, CloudNativePG, Helm,
Kustomize and ArgoCD. Those tools only pay off if we change how we work
as well. Running a GitOps platform by hand gives you the complexity of
Kubernetes plus the risk of manual work.

These ten principles are the agreements we use to settle discussions. When
two options seem equally good, pick the one that fits the principles
better. When a principle gets in the way, raise it and change it through a
pull request. The principles are code too.

## From → to

| We are moving from... | ...to |
|---|---|
| Logging in to a server to fix something | Opening a pull request |
| "I think the config is..." | Reading the config in git |
| One big repo with everything in it | Small repos, one artifact each |
| "Which version runs in prod?" | A version tag that traces back to a commit |
| Testing by hand before a release, when there's time | A pipeline that tests every change |
| A release as a project | A release as a git tag |
| Changes approved in a meeting | Changes reviewed in a pull request |
| Knowledge in people's heads | Knowledge in READMEs, code and pipelines |

## The principles

### 1. Everything is code

If it isn't in git, it doesn't exist.

- Cluster definitions, Helm values, Kustomize overlays, ArgoCD
  ApplicationSets, images, pipelines, monitoring, alert rules, dashboards
  and runbooks all live in git.
- A setting changed by hand is a setting we will lose.
- Documentation lives next to the code it describes: every repo has a
  README that explains what it is, how to build it and how to release it.

### 2. Git is the source of truth, the cluster follows

We change git, ArgoCD changes the cluster.

- No `kubectl edit`, `kubectl apply` or `psql ALTER SYSTEM` to change
  desired state. Read-only access for troubleshooting is fine.
- Drift between git and a cluster is a bug, not a status quo. ArgoCD shows
  it, and we fix it.
- In an emergency we may act by hand (break glass), but the change goes
  into git right after, and we review why the pipeline couldn't help us.

### 3. Every change goes through a pull request

The pull request is our change process.

- A pull request has a description of what and why, a green pipeline and
  at least one reviewer.
- Reviewing is part of the job, not an interruption of it. A pull request
  waiting for review blocks a colleague.
- `main` is always releasable. Work in progress lives on a branch.

### 4. One artifact, one repo. Repos are free

Decompose into small artifacts, each with its own repo, pipeline and
version.

- Typical split: one repo for the **container image**, one for the **Helm
  chart**, one for the **deploy configuration** (values and overlays per
  environment) and one for the **ArgoCD ApplicationSets**.
- A repo has one reason to change, one pipeline and one release cycle.
  That keeps pipelines fast, reviews small and ownership clear.
- Creating a repo costs minutes. Untangling a repo that does everything
  costs months. When in doubt, split.
- Shared pipeline logic goes into reusable workflows or templates, not into
  copies.

### 5. A version is a git tag

Every artifact version traces back to exactly one commit.

- A release starts with a git tag (`v1.4.0`). The pipeline builds the
  artifact and publishes it with that same version: image `1.4.0`, chart
  `1.4.0`.
- Versions are immutable. We never overwrite a published image or chart.
  A fix is a new version.
- We use [Semantic Versioning](https://semver.org): a major bump warns the
  consumer that something breaks.
- No `latest` in anything that gets deployed. A deployment pins an exact
  version, so "what runs in prod?" is answered by git.

### 6. Build once, promote everywhere

The same artifact goes to test, acceptance and production. Only the
configuration differs.

- Promoting is a pull request on the deploy configuration that bumps a
  version, first for test, then for acceptance, then for production.
- Environments differ in configuration, not in code. Keep overlays thin:
  a base that holds what is shared, and per environment only what really
  differs (size, replicas, endpoints, secrets references).
- If an overlay starts to look like a copy of the base, the base or the
  chart is missing a parameter. Fix it there.

### 7. If it isn't tested, it's broken

The pipeline proves a change works, not a colleague's gut feeling.

- **Lint** everything: YAML, Helm (`helm lint`), Kubernetes manifests
  (schema validation), Dockerfiles, shell scripts.
- **Unit test** what we write: chart templates (rendered output), scripts,
  policies.
- **End-to-end test** on a real, throwaway cluster (for example kind) with
  the operator installed: deploy a cluster, connect, fail over, back up,
  restore, upgrade.
- A backup is only a backup once a pipeline has restored it.
- A bug that reached production gets a test, so it can't come back.

### 8. Let the pipeline do the release

If we do it twice, we automate it the third time.

- A tag builds, scans, signs and publishes the artifact. Nobody builds
  images or charts on a laptop.
- New versions of dependencies (base images, charts, operators) arrive as
  automated pull requests (for example Renovate), and the pipeline tells
  us whether they are safe.
- Deploying is merging. ArgoCD takes it from there.
- Toil we keep doing by hand goes on the backlog, with an estimate of the
  time it costs us.

### 9. Upstream first: extend, don't fork

We stand on the shoulders of the community, and give back.

- Use upstream operators, charts and images where they fit. Our own image
  starts `FROM` the upstream image and adds only what we need.
- Keep our diff from upstream small, visible and documented, so upgrades
  stay cheap.
- When upstream lacks something, open an issue or pull request there
  before building a workaround here.

### 10. Small steps, fast feedback, no blame

Small changes are easy to review, easy to test and easy to undo.

- Prefer five small pull requests over one big one.
- Rolling back is a `git revert`, not a night of manual work.
- Something broke? We fix the system, not the person: what was missing in
  the code, the test or the pipeline that let it through?
- Share what you learn: a demo, a README, a pull request description that
  explains why.

## How the artifacts fit together

```mermaid
flowchart LR
  subgraph image["Image repo"]
    it["tag v1.4.0"]
  end
  subgraph chart["Chart repo"]
    ct["tag v2.1.0"]
  end
  subgraph registry["Artifact registry"]
    img["image:1.4.0"]
    chr["chart:2.1.0"]
  end
  subgraph deploy["Deploy config repo"]
    dt["test values: chart 2.1.0"]
    dp["prod values: chart 2.0.3"]
  end
  subgraph appsets["ApplicationSets repo"]
    as["which apps, which clusters"]
  end
  it -- CI build + publish --> img
  ct -- CI build + publish --> chr
  img -. referenced by .-> chr
  chr -. pinned in .-> dt
  chr -. pinned in .-> dp
  as --> argo["ArgoCD"]
  dt --> argo
  dp --> argo
  argo --> k8s["Kubernetes clusters"]
```

1. A tag on the image repo produces an image with the same version.
2. The chart references an image version. A tag on the chart repo
   produces a chart with the same version.
3. The deploy config pins a chart version per environment. Promoting is a
   pull request that bumps that pin.
4. The ApplicationSets define which applications run on which clusters,
   and point ArgoCD at the deploy config.

## What this asks of you

- Learn the tools: git branching and pull requests, Helm, Kustomize,
  ArgoCD, a CI system. Pair with someone who knows them, and teach what you
  know about PostgreSQL in return.
- Accept that the first pipeline takes longer than doing it by hand. The
  tenth deployment doesn't.
- Hold each other to these principles, kindly, in reviews.

## References

- [OpenGitOps principles](https://opengitops.dev)
- [The Twelve-Factor App](https://12factor.net)
- [Semantic Versioning](https://semver.org)
- [CloudNativePG documentation](https://cloudnative-pg.io/documentation/)
- [Argo CD ApplicationSets](https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/)
