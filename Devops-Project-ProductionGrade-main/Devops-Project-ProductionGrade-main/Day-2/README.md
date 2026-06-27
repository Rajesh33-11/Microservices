# ⚙️ Day-2 Operations Guide

> **Concept:** Day 1 is about getting things built and deployed. **Day 2 is about keeping them running, scaling them, updating them, and fixing them when they break.**

---

## 📋 Day-2 Activities Overview

In DevOps, **Day-2 Operations (Run / Maintain / Improve)** involve observability, maintenance, scaling, and incident response. Now that your EKS platform and GitOps pipelines are deployed (Day 1), here are the standard Day-2 tasks for your production platform.

| Category | # | Task | Focus |
|----------|---|------|-------|
| **Observability** | 1 | Monitor Health via Grafana & Prometheus | Proactive Monitoring |
| **Observability** | 2 | Centralized Log Troubleshooting via Loki | Incident Response |
| **Scaling** | 3 | Trigger & Validate Auto-Scaling (HPA & CA) | Capacity Management |
| **Maintenance** | 4 | Perform a GitOps Application Upgrade | Safely Updating Apps |
| **Maintenance** | 5 | Perform a GitOps Rollback | Reverting Bad Changes |
| **Security** | 6 | Review Vulnerability Scans (Trivy) | Continuous Security |
| **FinOps** | 7 | Cost Optimization & Environment Teardown | Cloud Cost Management |

---

## ✅ Task 1: Proactive Monitoring (Metrics Dashboards)

### Objective
Ensure the platform is healthy using the Prometheus + Grafana stack.

### Steps
```bash
# 1. Port-forward to Grafana (if outside standard ingress)
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80 &

# 2. Open http://localhost:3000 in your browser
# Username: admin | Password: <from your values file>
```
**Day-2 Action:**
- Check the **Kubernetes Cluster Overview** dashboard.
- Look for pod CPU/Memory utilization to identify any memory leaks or CPU throttling.
- Check the **API Server** latency.

---

## ✅ Task 2: Log Troubleshooting (Incident Response)

### Objective
Diagnose a mock application issue using structured logs via Loki.

### Steps
Instead of using `kubectl logs` across dozens of pods, we use Loki.
```bash
# 1. In Grafana, navigate to Explore → Select "Loki" Data Source
# 2. Run a PromQL/LogQL query to find errors in the product-service:
{app="product-service", namespace="techitfactory-prod"} |= "error"

# Or find HTTP 500 status codes in API gateway:
{app="api-gateway"} |= "status=500"
```
**Day-2 Action:**
Identifying cross-service issues by correlating logs with metric spikes.

---

## ✅ Task 3: Trigger & Validate Auto-Scaling

### Objective
Ensure the system scales correctly under sudden user load.

### Steps
```bash
# 1. Generate fake traffic to the API Gateway
kubectl run load-generator --image=busybox --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://api-gateway.techitfactory/health; done"

# 2. Watch the Horizontal Pod Autoscaler (HPA) dynamically scale pods
kubectl get hpa -n techitfactory -w

# 3. Watch the Cluster Autoscaler provision new EC2 nodes if pods go into 'Pending'
kubectl get nodes -w
```
**Day-2 Action:**
Confirm that your Auto Scaling Groups (ASGs) add worker nodes within 2-3 minutes of rapid application scaling.

---

## ✅ Task 4: GitOps Application Upgrade

### Objective
Deploy a new version of an application without touching `kubectl`.

### Steps
On Day-2, you **never** run `kubectl set image`. You update Git.

```bash
# 1. Clone the GitOps repository
cd C:\Users\USER\Downloads\DevOps-Project-2026\techitfactory-gitops

# 2. Update the image tag in the application's dev values file
# environments/dev/services/frontend-values.yaml -> change tag from v1 to v2

# 3. Commit and push
git commit -am "chore: upgrade frontend to v2"
git push
```
**Day-2 Action:**
Watch ArgoCD detect the Git change, sync the state, and perform a rolling update on the `frontend` Deployment. Ensure zero downtime.

---

## ✅ Task 5: Incident Response — GitOps Rollback

### Objective
Revert a bad release safely.

### Steps
If `v2` of the frontend contains a critical bug, rollback is simple in a GitOps model:
```bash
# 1. Revert the commit in Git
git revert <commit-hash-of-v2-upgrade>
git push origin main
```
**Day-2 Action:**
ArgoCD reads the `main` branch, sees the state has returned to `v1`, and dynamically scales down `v2` pods while scaling up `v1` pods.

---

## ✅ Task 6: Continuous Security (Trivy Scans)

### Objective
Maintain compliance and patch vulnerabilities.

**Day-2 Action:**
- Review the GitHub Actions output for the `techitfactory-app` repo.
- Check the Trivy security scan step.
- Update base images in Dockerfiles (e.g., `node:18-alpine` -> `node:18.17-alpine`) to patch critical CVEs discovered post-launch.

---

## ✅ Task 7: FinOps (Cost Optimization / Teardown)

### Objective
Shut down idle environments to prevent AWS billing shock.

### Steps
```bash
# Run the automated teardown workflow to destroy Dev/Staging environments
# when developers log off.
cd C:\Users\USER\Downloads\DevOps-Project-2026
make down
```
**Day-2 Action:**
Track AWS costs using AWS Cost Explorer tag filtering (e.g., Tag: `Environment=dev`). Ensure orphaned resources (like orphaned EBS Volumes or Elastic IPs) are cleaned up.

---

## 📚 What makes a great Day-2 Engineer?
- **Proactive, not reactive:** You fix capacity *before* the outage.
- **Git as the only interface:** You resist the urge to hotfix live clusters manually.
- **Data-driven:** You base decisions on Grafana dashboards, not guesses.
