# 🔒 Security Requirements & Hardening Guide

> This document outlines the advanced security requirements and hardening steps to take the `DevOps-Project-2026` EKS platform from "baseline production" to "enterprise banking/healthcare grade."

---

## 1. Kubernetes & Cluster Security

### 1.1 Policy Enforcement (OPA Gatekeeper / Kyverno)
Currently, Kubernetes allows deployments as long as RBAC permits it. We need to implement validating webhooks.
*   **Requirement:** Enforce Pod Security Standards (PSS) at the "Restricted" level.
*   **Action Items:**
    *   Install **Kyverno** or **OPA Gatekeeper**.
    *   Block containers running as `root` (UID 0).
    *   Block containers running with `allowPrivilegeEscalation: true`.
    *   Require read-only root filesystems (`readOnlyRootFilesystem: true`).
    *   Ensure all container images come from trusted registries (e.g., `*.dkr.ecr.ap-south-1.amazonaws.com`).

### 1.2 Kubernetes Network Policies
By default, all pods in EKS can communicate with all other pods. 
*   **Requirement:** Implement a "Default Deny" network policy and explicitly whitelist required traffic.
*   **Action Items:**
    *   Install a CNI that supports Network Policies (e.g., Calico or AWS VPC CNI with Network Policy support enabled).
    *   Apply a `DefaultDeny` policy to the `techitfactory-prod` namespace.
    *   Create policies allowing `api-gateway` to talk to `product-service`, `cart-service`, and `order-service`.
    *   Create policies preventing `frontend` from talking directly to the `MongoDB` backend.

### 1.3 Secret Management (External Secrets Operator)
Currently, secrets might be stored in plain Kubernetes Secrets (base64 encoded).
*   **Requirement:** Kubernetes Secrets should never be stored in Git, even if encrypted, and should be synced securely from an external vault.
*   **Action Items:**
    *   Deploy **External Secrets Operator (ESO)**.
    *   Store all sensitive data (DB passwords, API keys) in **AWS Secrets Manager** or **HashiCorp Vault**.
    *   Configure ESO to automatically sync these secrets into native Kubernetes secrets in memory.

---

## 2. Infrastructure & Cloud Security (AWS)

### 2.1 AWS WAF (Web Application Firewall)
The current architecture exposes the Application Load Balancer (ALB) directly to the internet.
*   **Requirement:** Protect against OWASP Top 10 vulnerabilities (SQLi, XSS, etc.) and DDoS attacks.
*   **Action Items:**
    *   Enable **AWS WAFv2** on the public-facing ALB.
    *   Attach AWS Managed Rules (Common Rule Set, Known Bad Inputs, Amazon IP Reputation list).

### 2.2 Private EKS Endpoint
The EKS API server endpoint might be public for easy `kubectl` access from the internet.
*   **Requirement:** The Kubernetes API server must not be exposed to the public internet.
*   **Action Items:**
    *   Update Terraform to set `endpoint_public_access = false` and `endpoint_private_access = true`.
    *   Access the cluster via AWS VPN (Client VPN) or AWS Systems Manager (SSM) bastion host.

### 2.3 IAM Hardening
*   **Requirement:** Ensure absolute least-privilege for IRSA (IAM Roles for Service Accounts).
*   **Action Items:**
    *   Review current IRSA policies attached to `product-service`, `cart-service`, etc. Ensure S3 or DynamoDB permissions specify exact ARNs, not `*`.
    *   Periodically run **AWS IAM Access Analyzer** to find unused permissions.

---

## 3. CI/CD & Pipeline Security

### 3.1 Advanced Container Scanning & SBOM
Trivy is currently used to scan for CVEs. We need to expand this.
*   **Requirement:** Generate and sign Software Bill of Materials (SBOMs) for supply chain security.
*   **Action Items:**
    *   Add **Syft** or **Trivy SBOM generation** to the GitHub Actions pipeline.
    *   Implement **Cosign (Sigstore)** to cryptographically sign container images after the Trivy scan passes.
    *   Use Kyverno to verify the Cosign signature before allowing the image to run in the cluster.

### 3.2 Dynamic Application Security Testing (DAST)
*   **Requirement:** Test the running application for vulnerabilities.
*   **Action Items:**
    *   Integrate **OWASP ZAP** into the pipeline against the `dev` environment URL before promoting to `prod`.

---

## 4. Runtime Security

### 4.1 Threat Detection (Falco)
Metrics (Prometheus) show performance; we need runtime security logs.
*   **Requirement:** Detect malicious activity *inside* running containers.
*   **Action Items:**
    *   Deploy **Sysdig Falco** as a DaemonSet.
    *   Configure Falco rules to alert if:
        *   A shell (`/bin/bash`) is spawned inside a container.
        *   Unexpected binaries are executed.
        *   Sensitive files (like `/etc/shadow` or token paths) are read by the application.
    *   Send Falco alerts to Grafana Loki or a Slack channel.
