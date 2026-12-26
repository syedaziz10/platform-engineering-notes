# DevSecOps Labs 🛡️

Hands-on labs for **Kubernetes, OpenShift, and DevSecOps** — small, runnable examples that show how production platforms scale, heal, and ship securely.

By [Syed Aziz (@syedaziz10)](https://github.com/syedaziz10) — Cloud & DevSecOps Engineer, multi-cloud, OpenShift & Kubernetes.

## Labs

| # | Lab | What you learn |
|---|---|---|
| 1 | Kubernetes resilience: HPA, PDB & probes | Autoscaling on CPU, protecting availability during disruptions, liveness/readiness/startup probes |
| 2 | OpenShift hello app: Route, scale & self-healing | Deploy an app, expose it with a Route, scale replicas, delete a pod and watch it heal |
| 3 | Pipeline security gates | SonarQube quality gate + Trivy image/IaC scanning failing the build on critical findings |

---

## Lab 1 — Kubernetes: HPA, PodDisruptionBudget & probes

Key ideas:
- **Readiness probe** — only send traffic to pods that are ready.
- **Liveness probe** — restart containers that are stuck.
- **Startup probe** — give slow-starting apps time before liveness checks begin.
- **HPA** — scale replicas automatically on CPU/memory (requires metrics-server).
- **PDB** — keep a minimum number of pods available during voluntary disruptions (drains, upgrades).

```bash
kubectl apply -f kubernetes/resilience.yaml
kubectl get deploy,pods,hpa,pdb
kubectl describe hpa hello-hpa
# Generate load, then watch replicas scale:
kubectl get hpa hello-hpa -w
```

Manifest: [`kubernetes/resilience.yaml`](kubernetes/resilience.yaml) — Deployment with probes and resource requests/limits, Service, HPA (2–6 replicas, 60% CPU), and PDB (`minAvailable: 1`).

## Lab 2 — OpenShift: hello app, Route, scale & self-healing

```bash
oc new-project devsecops-labs
oc new-app --name=hello --image=nginxinc/nginx-unprivileged:stable-alpine --as-deployment-config=false
oc expose svc/hello            # creates a Route
oc get route hello             # open the HOST/URL in a browser
oc scale deploy/hello --replicas=3
oc get pods -w
# Self-healing: delete a pod and watch OpenShift recreate it
oc delete pod <pod-name>
oc get pods -w
```

What to observe: the Route gives the app a public hostname, scaling adds pods behind the Service, and deleting a pod triggers the Deployment to restore the desired replica count automatically.

## Lab 3 — Pipeline security gates (SonarQube + Trivy)

Shift security left: fail the pipeline before a vulnerable image is ever deployed.

1. **SAST / quality gate — SonarQube:** scan source code; the pipeline waits for the quality gate and fails if it does not pass.
2. **Image & IaC scan — Trivy:** scan the built container image (and Terraform/Kubernetes files) and fail on `HIGH,CRITICAL` fixable vulnerabilities.
3. **Deploy only on green:** ArgoCD syncs the new image only after both gates pass.

Example GitLab CI: [`.gitlab-ci.yml`](.gitlab-ci.yml) with `test → sonar → build → trivy → deploy` stages. The same gates map directly to Jenkins (`withSonarQubeEnv` + `waitForQualityGate`, Trivy CLI step) and GitHub Actions.

```bash
# Run Trivy locally against any image:
trivy image --severity HIGH,CRITICAL --exit-code 1 nginxinc/nginx-unprivileged:stable-alpine
```

## Prerequisites
- A Kubernetes cluster (kind/minikube/k3s) with metrics-server, or an OpenShift cluster / Developer Sandbox
- `kubectl` and/or `oc` CLI
- Optional: SonarQube, Trivy, Jenkins/GitLab, ArgoCD, Prometheus & Grafana

## Roadmap
- [ ] Terraform multi-cloud modules (AWS / Azure / GCP)
- [ ] ArgoCD GitOps app-of-apps
- [ ] Prometheus + Grafana dashboards and alerts
- [ ] OpenShift Virtualization notes (EX316 preparation)

> Secure by design, automated by default, observable in production.
