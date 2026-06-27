# ⚙️ Day-2 Operations Results

> Document your Day-2 Maintenance, Monitoring, and Incident Response activities here.
> This report proves you can handle production-level responsibilities.

---

## 📊 Observability Assessment

| Service | Status | Observations |
|---------|--------|--------------|
| Prometheus Metrics | [ ] Healthy | Ensure scrape targets > 95% Up |
| Grafana Dashboards | [ ] Healthy | Confirm pod overview renders |
| Loki Logging | [ ] Healthy | Perform a `|= error` search |

**Anomaly Notes:**
*(Example: "Noticed intermittent 502s from api-gateway during autoscaling test")*

---

## 📈 Auto-Scaling Execution

**Test Date & Time:** `<timestamp>`

1. **Before test:** Active Replicas: `X`
2. **During peak load:** Peak CPU: `Y%`, Active Replicas: `Z`
3. **Nodes added:** `N` (Via Cluster Autoscaler if Pending)
4. **Time to scale down:** `M` minutes

**HPA Observation:**
*(Paste your `kubectl get hpa` output here during load)*

---

## 🔄 GitOps Deploy / Rollback

### Application Upgrade
| Component | Git Hash | Version Upgraded To | Sync Status |
|-----------|----------|---------------------|-------------|
| frontend  | `<hash>` | `v2.0` | 🟢 Synced & Healthy |

### Application Rollback
| Component | Git Hash Reverted To | Version Reverted To | Reason |
|-----------|----------------------|---------------------|--------|
| frontend  | `<hash>` | `v1.0` | Simulated critical crash bug |

---

## 🔒 Security Posture

**Latest Trivy Scan Results:**
- **CRITICAL:** `0`
- **HIGH:** `3`

**Actions taken:**
*(Example: "Patched Node.js base image in frontend Dockerfile to v18.17 to resolve CVE-2023-XXXX")*

---

## 💰 FinOps & Cost Reporting

**Daily Average Cost Estimate:** `$X.XX`

| Orphaned Resources Checked | Action Taken |
|----------------------------|--------------|
| Unattached EBS Volumes | Cleared 2 volumes, saved ~$1.50/mo |
| Unassociated Elastic IPs | `0` found |
| Dev Environment Status | Teardown complete via `make down` |

---

## Notes & Retrospective
- *What went well?*
- *What broke during testing?*
- *Where is the next operational bottleneck?*
