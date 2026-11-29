# squareops-security-sensor

Continuous Kubernetes security for [SquareOps Verity](https://squareops.com). This chart installs the
open-source [Kubescape operator](https://github.com/kubescape/helm-charts), configured read-only, and points
its runtime alerts at the SquareOps agent already running in the cluster.

The sensor never talks to anything outside the cluster. The SquareOps agent is what reports outward.

## Install

```bash
helm repo add squareops https://squareops.github.io/atmosly-helm-charts
helm repo update

helm install squareops-security-sensor squareops/squareops-security-sensor \
  --namespace squareops-security --create-namespace \
  --set kubescape-operator.clusterName=<your-cluster-name>
```

First install takes 7 to 8 minutes: six images are pulled and the vulnerability database is downloaded
(about 5 minutes) before the first scan runs.

## What it reports, and how quickly

| | Delay |
|---|---|
| Configuration findings on workloads | about 15 seconds after a change |
| RBAC findings (roles and bindings) | a few minutes |
| Runtime alerts | under a second |
| Image vulnerabilities | 2 to 3 minutes after a workload starts |

**Workloads already running when the sensor is installed are not image-scanned until they next restart.**
The sensor can only build a complete profile for a container whose start it saw. Restarting a workload
produces its image scan within about 3 minutes.

## What it reads

Workloads (deployments, statefulsets, daemonsets, jobs, cronjobs, pods), nodes, namespaces, configmaps,
services, and — with `rbacVisibility.enabled` (the default) — roles, rolebindings, clusterroles and
clusterrolebindings. All read-only.

It does **not** read Secrets cluster-wide. Two controls therefore report `incompleteCoverage` rather than a
clean pass, and the operator logs `unable to get secret "regcred"` for namespaces using an image-pull
Secret. Both are expected.

It does not enforce, block, kill or change anything.

## Requirements

- Kubernetes 1.27 or later, Linux nodes, amd64 or arm64.
- A working default StorageClass. Without one the `storage` pod stays Pending and the node agents crash-loop
  waiting for it; install with `--set kubescape-operator.configurations.persistence=disable` to keep results
  in memory instead (they are lost on a restart).
- Outbound access to `quay.io`, `ghcr.io` and `grype.anchore.io`.
- Not supported: EKS Fargate, GKE Autopilot, Windows nodes — the node agent needs host access.

## Resources

Per node: 100m CPU / 180Mi requested (about 25m / 200Mi measured). Fixed services: 700m / 1,900Mi requested
(about 15m / 300Mi idle, bursting to 260m / 260Mi during scans).

## Values worth knowing

| Key | Default | Why |
|---|---|---|
| `rbacVisibility.enabled` | `true` | Adds read-only access to roles and bindings. Without it the operator cannot watch RBAC and 21 controls, including the privilege-escalation family, are never evaluated. |
| `kubescape-operator.clusterName` | `""` | Required. Verity matches results to the cluster by this name. |
| `kubescape-operator.configurations.persistence` | `enable` | Set to `disable` on clusters with no dynamic volume provisioner. |
| `kubescape-operator.capabilities.admissionController` | `disable` | Its alerts only reach the operator's own log, never the agent, so enabling it costs rules and buys nothing. |

## Uninstall

```bash
helm uninstall squareops-security-sensor -n squareops-security
```

Helm leaves the namespace, 6 CRDs, 3 API services and 2 Secrets behind. To remove them:

```bash
kubectl delete ns squareops-security
kubectl get crd -o name | grep kubescape | xargs -r kubectl delete
kubectl get apiservices -o name | grep -E 'kubescape|spdx' | xargs -r kubectl delete
```
