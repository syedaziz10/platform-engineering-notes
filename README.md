# Platform Engineering Notes

Reference implementations and working notes from production platform work — Kubernetes and OpenShift operations, delivery pipelines, and the security controls around them. Kept deliberately small: each item is the pattern I reach for, with the reasoning attached.

## Contents

### Workload resilience on Kubernetes
[`kubernetes/resilience.yaml`](kubernetes/resilience.yaml)

A baseline Deployment pattern: startup, readiness, and liveness probes tuned separately, resource requests set so the HPA has something meaningful to measure, an HPA scaling 2–6 replicas at 60% CPU, and a PodDisruptionBudget so node drains and cluster upgrades do not take the service below one available pod.

Notes:
- Readiness gates traffic; liveness restarts a wedged process. Conflating the two causes cascading restarts under load.
- HPA utilization is relative to requests. Without realistic requests the autoscaler is guessing.
- A PDB only constrains voluntary disruptions. It will not save you from a node failure, and an overly strict PDB will block cluster maintenance.

```bash
kubectl apply -f kubernetes/resilience.yaml
kubectl get deploy,pods,hpa,pdb
kubectl describe hpa hello-hpa
```

### OpenShift: exposing and scaling a workload

```bash
oc new-project platform-notes
oc new-app --name=hello --image=nginxinc/nginx-unprivileged:stable-alpine --as-deployment-config=false
oc expose svc/hello
oc get route hello
oc scale deploy/hello --replicas=3
oc get pods -w
```

The Route terminates at the router and forwards to the Service, so scaling and pod replacement happen behind a stable hostname. Deleting a pod is the quickest sanity check that the Deployment, not an individual pod, owns the desired state.

### CI/CD security gates
[`.gitlab-ci.yml`](.gitlab-ci.yml)

Pipeline structure used across projects: test, SonarQube analysis with the quality gate enforced (`sonar.qualitygate.wait=true`), image build, then Trivy scans of both the image and the IaC/configuration in the repo. High and critical fixable findings fail the pipeline; deployment is a GitOps sync (ArgoCD) that only happens on a green pipeline, so what runs in the cluster is always traceable to a commit that passed the gates.

The same stages map to Jenkins (`withSonarQubeEnv` / `waitForQualityGate` plus a Trivy step) — the tooling changes, the gate placement does not.

## Stack

Kubernetes · OpenShift · Terraform · ArgoCD · Jenkins · GitLab CI · SonarQube · Trivy · Prometheus · Grafana · Linux


## Reference flow

```mermaid
flowchart LR
    A[Commit] --> B[CI pipeline]
    B --> C[SonarQube gate]
    C --> D[Trivy scan]
    D --> E[ArgoCD sync]
    E --> F[Deployment: probes + requests]
    F --> G[HPA 2-6 replicas]
    F --> H[PDB minAvailable 1]
    G --> I[Service / Route]
```
