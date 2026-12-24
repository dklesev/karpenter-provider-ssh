<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo.svg" alt="" width="140">
</picture>

# karpenter-provider-ssh

**Karpenter for machines you already own.**<br>
Joins SSH-reachable hosts to your cluster when pods need them, and releases them when they don't.

[![CI](https://github.com/dklesev/karpenter-provider-ssh/actions/workflows/ci.yaml/badge.svg)](https://github.com/dklesev/karpenter-provider-ssh/actions/workflows/ci.yaml)
[![Release](https://img.shields.io/github/v/release/dklesev/karpenter-provider-ssh?include_prereleases&sort=semver)](https://github.com/dklesev/karpenter-provider-ssh/releases)
[![Karpenter](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdklesev%2Fkarpenter-provider-ssh%2Fmain%2Fgo.mod&search=sigs%5C.k8s%5C.io%2Fkarpenter%20%28v%5Cd%2B%5C.%5Cd%2B%29&replace=%241&label=karpenter&color=274bb0)](https://karpenter.sh)
[![Go](https://img.shields.io/github/go-mod/go-version/dklesev/karpenter-provider-ssh?logo=go&label=go)](go.mod)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dklesev/karpenter-provider-ssh/badge)](https://scorecard.dev/viewer/?uri=github.com/dklesev/karpenter-provider-ssh)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-1d6e5e)](LICENSE)

[Quick start](#quick-start) · [Documentation](https://dklesev.github.io/karpenter-provider-ssh/) · [Architecture](docs/architecture.md) · [FAQ](docs/faq.md) · [Roadmap](ROADMAP.md)

</div>

---

A [Karpenter](https://karpenter.sh) provider that autoscales **cluster
membership of pre-existing hosts** instead of creating machines. It exists for
the common on-prem reality where **SSH is all you get**: a fixed set of VMs or
bare-metal machines, no provisioning API, no BMC automation.

> [!NOTE]
> If your infrastructure *can* create machines on demand (a cloud API, proxmox,
> a Cluster API provider), prefer that: provisioned capacity beats a fixed pool.

## How it works

| | step | what happens |
|:-:|---|---|
| **1** | **Claim** | Pods are pending. Karpenter asks for a node, the provider locks a matching host from the pool. |
| **2** | **Join** | It connects over SSH and joins the host to the cluster. `install` runs once per host; every later join is warm. |
| **3** | **Run** | The node is Ready and pods schedule. On EKS Hybrid Nodes, billing starts here. |
| **4** | **Leave** | The node is idle. Karpenter drains it, the provider disconnects it, and the host waits **warm** in the pool. Billing stops. |

How a host joins is a pluggable [`SSHJoinProfile`](docs/join-profiles.md):

- **`nodeadm-ssm`** targets **EKS Hybrid Nodes**, the flagship use case:
  attachment itself is billed there (**$0.02 per vCPU-hour, idle or not**), so
  membership maps 1:1 onto the invoice.
- **`tls-bootstrap`** works against any conformant control plane (verified:
  kind, k0s, Exoscale SKS).

## Why not just leave the nodes attached?

| | always attached | karpenter-provider-ssh |
|---|---|---|
| **EKS Hybrid billing** | 24 h × vCPU × $0.02, idle or not | only while pods need the capacity |
| **Node identity** | static | preserved across leave/rejoin (same `mi-*`, zero activation use) |
| **Scale-up latency** | none | warm join: seconds · cold join: one-time install |
| **Operations** | manual join/drain scripts | upstream Karpenter: bin-packing, disruption budgets, consolidation |

## Features

- **Warm pool**: `leave` keeps binaries, images and (on EKS) the SSM
  registration, so a rejoin takes only as long as kubelet registration.
- **Billing-aware consolidation**: `SSHNodeClass.spec.pricePerCPUHour` feeds
  karpenter's cost model, so the savings it logs are your actual rate.
- **Self-healing**: a failed join releases the host as `Unhealthy` and karpenter
  retries elsewhere; a **zombie guard** removes hosts that rejoin on their own,
  e.g. after a reboot.
- **Profile drift**: bump `SSHJoinProfile.spec.version` and karpenter rolls
  joined nodes through the new install at a budgeted pace.
- **Verified execution (opt-in)**: hosts run only scripts signed by a key you
  keep **offline**. Without it, whoever can write an `SSHJoinProfile` has root
  on every host in the pool ([docs](docs/verified-exec.md)).
- **One Deployment**: karpenter core is compiled in. It
  [coexists](docs/coexistence.md) with another karpenter in the same cluster and
  ignores NodePools it doesn't own.

## Quick start

Needs `kubectl`, `git`, and **helm ≥ 3.13** (earlier helm cannot resolve an OCI
chart reference without `--version`). No Go toolchain.

```bash
# 0. clone — steps 1 and 4 apply manifests from the repo
git clone https://github.com/dklesev/karpenter-provider-ssh
cd karpenter-provider-ssh

# 1. karpenter.sh CRDs FIRST — greenfield clusters only (on a cluster that
#    already runs a karpenter, they exist and belong to it: skip this)
kubectl apply -f config/karpenter/     # or: make install (same thing, needs Go)

# 2. controller (helm, OCI package). It embeds karpenter core, so it needs the
#    CRDs from step 1 to be present — installed before them it crashloops.
helm install karpenter-provider-ssh \
  oci://ghcr.io/dklesev/charts/karpenter-provider-ssh \
  --namespace kpssh-system --create-namespace

# 3. pool SSH key
kubectl -n kpssh-system create secret generic pool-ssh-key \
  --from-file=privateKey=$HOME/.ssh/pool_ed25519

# 4. bootstrap RBAC — tls-bootstrap ONLY (skip for nodeadm-ssm/EKS Hybrid).
#    Without it the join token has no rights, the kubelet's CSR is never
#    approved, and the node never registers.
kubectl apply -f examples/bootstrap-rbac.yaml

# 5. inventory + classes (edit before applying)
kubectl apply -f examples/profile-tls-bootstrap.yaml   # or profile-nodeadm-ssm.yaml (EKS)
kubectl apply -f examples/host.yaml                    # one per pool host
kubectl apply -f examples/nodeclass.yaml
kubectl apply -f examples/nodepool.yaml                # nodepool-coexist.yaml on shared clusters
```

A pending pod that fits a host class now produces a NodeClaim, a join, and a
Ready node; an empty node consolidates back into the pool. The
[installation guide](docs/installation.md) has the full walkthrough, including
EKS Hybrid.

> [!IMPORTANT]
> Writing your own NodePool? Keep the template's
> `karpenter.dklesev.github.io/managed: "true"` label. The controller's default
> anti-affinity keys on it; without it, consolidation may evict the controller
> off its own node ([api.md](docs/api.md#labels-and-annotations)).

## Documentation

Rendered site: **<https://dklesev.github.io/karpenter-provider-ssh/>**

| to… | read |
|---|---|
| **Understand** | [Concepts](docs/concepts.md) · [Architecture](docs/architecture.md) · [FAQ](docs/faq.md) · [Design decisions](docs/adr/README.md) |
| **Set up** | [Installation](docs/installation.md) · [Join profiles](docs/join-profiles.md) · [Coexistence](docs/coexistence.md) · [Raspberry Pi / SBC fleets](docs/sbc.md) |
| **Operate** | [Operations](docs/operations.md) · [Troubleshooting](docs/troubleshooting.md) · [Security](docs/security.md) · [Verified execution](docs/verified-exec.md) |
| **Reference** | [API](docs/api.md) · [Helm chart](charts/karpenter-provider-ssh/README.md) · [Development](docs/development.md) |

**kpssh** is the project's short name. You will meet it in the default namespace
(`kpssh-system`), the join-script environment (`KPSSH_*`) and the static
providerID scheme (`kpssh://<pool-ns>/<host>`).

## Status

Young project, verified end-to-end on five targets: kind, k0s, Exoscale SKS,
EKS Hybrid Nodes on a live cluster, and a Raspberry Pi 4 edge pool.

- **Kubernetes** 1.31+ (CI exercises 1.34: envtest + kind).
- **API** is `v1beta1`: breaking changes bump the minor version and ship with
  migration steps in the release notes, until a battle-tested `v1`.
- **Known limits**: a host class advertises the *smallest* capacity among its
  hosts, and a class mixing architectures is skipped entirely (split it per
  arch). Full list and plans: [ROADMAP.md](ROADMAP.md).
- **Releases** follow semver; each publishes a multi-arch image
  (`ghcr.io/dklesev/karpenter-provider-ssh`) and a helm chart
  (`oci://ghcr.io/dklesev/charts/karpenter-provider-ssh`).

## Contributing

Conventional commits; `make test lint helm-lint` must pass, see
[CONTRIBUTING.md](CONTRIBUTING.md). Questions: [SUPPORT.md](SUPPORT.md).
Vulnerabilities: [SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE), same as karpenter.
