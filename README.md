# Weekend Recon: Node.js Base Image Security Scan

## Project Overview

This project documents the results of a vulnerability assessment performed on the official **Node.js 18 Alpine** Docker image using **Trivy** as part of a DevSecOps security workflow.

The objective was to identify known vulnerabilities before deploying an e-commerce backend application, demonstrating the "shift-left" security principle by detecting security issues during the development stage rather than after deployment.

---

## Objectives

- Pull the official `node:18-alpine` Docker image.
- Scan the image using Trivy.
- Analyze the identified vulnerabilities.
- Prioritize the highest-risk CVEs.
- Document findings and remediation recommendations.
- Commit the security report to GitHub.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Docker | Container runtime |
| Trivy v0.72.0 | Vulnerability Scanner |
| Node.js | Target Container Image |
| Alpine Linux 3.21.3 | Base Operating System |
| Git & GitHub | Version Control |

---

## Target Image

| Property | Value |
|----------|-------|
| Image | node:18-alpine |
| Node Version | 18.20.8 |
| Operating System | Alpine Linux 3.21.3 |
| Architecture | amd64 |
| Scanner | Trivy 0.72.0 |

---

# Scan Summary

The Trivy scan detected multiple known vulnerabilities affecting packages installed within the container image.

### Vulnerability Breakdown

| Severity | Status |
|----------|--------|
| CRITICAL | Detected |
| HIGH | Detected |
| MEDIUM | Detected |
| LOW | Detected |

Most of the findings were associated with:

- OpenSSL (`libcrypto3`)
- BusyBox
- BusyBox Shell (`busybox-binsh`)

The scan indicates that security updates are available for the affected packages.

---

# Top 2 Priority Vulnerabilities

## 1. CVE-2026-31789 (CRITICAL)

### Package

```
libcrypto3 (OpenSSL)
```

### Severity

```
CRITICAL
CVSS Score: 9.8
```

### Description

A heap buffer overflow vulnerability exists in OpenSSL during the processing of specially crafted X.509 certificates.

### Risk

If an application processes a malicious certificate, an attacker could potentially:

- Crash the application
- Execute arbitrary code
- Compromise the confidentiality, integrity, and availability of the server

### Fixed Version

```
libcrypto3 3.3.7-r0
```

### Recommendation

Upgrade OpenSSL to the latest patched version before deploying the application.

---

## 2. CVE-2025-15467 (HIGH)

### Package

```
libcrypto3 (OpenSSL)
```

### Severity

```
HIGH
```

### Description

A stack buffer overflow vulnerability exists when parsing specially crafted CMS (Cryptographic Message Syntax) messages.

### Risk

An attacker could send a malicious encrypted message capable of causing:

- Application crash
- Denial of Service (DoS)
- Potential Remote Code Execution (RCE)

### Fixed Version

```
libcrypto3 3.3.6-r0
```

### Recommendation

Update OpenSSL to a patched release before production deployment.

---

# Additional Findings

The scan also detected vulnerabilities affecting BusyBox.

| CVE | Severity | Package |
|------|----------|----------|
| CVE-2024-58251 | Medium | busybox |
| CVE-2025-46394 | Low | busybox |

Although these vulnerabilities are lower priority than the OpenSSL issues, they should still be addressed during routine image updates.

---

# Security Recommendations

- Upgrade the affected OpenSSL packages to their fixed versions.
- Rebuild the Docker image using the latest patched Node.js Alpine image.
- Scan container images before every deployment.
- Integrate Trivy into the CI/CD pipeline.
- Continuously monitor container images for newly disclosed CVEs.
- Use only trusted and officially maintained base images.

---

# Commands Used

## Pull the Image

```bash
docker pull node:18-alpine
```

## Scan the Image

```bash
docker run --rm \
-v /var/run/docker.sock:/var/run/docker.sock \
aquasec/trivy image node:18-alpine
```

## Generate JSON Report

```bash
docker run --rm \
-v /var/run/docker.sock:/var/run/docker.sock \
-v $(pwd):/output \
aquasec/trivy image \
-f json \
-o /output/node18_scan.json \
node:18-alpine
```

---

# AI Analysis

## Prompt Used

> I am preparing to deploy an e-commerce backend on the node:18-alpine Docker image. Analyze these Trivy scan results. Identify the top 2 vulnerabilities (CVEs) I need to be aware of, and explain in simple terms how an attacker might exploit them.

## AI Summary

The analysis identified two OpenSSL vulnerabilities as the highest-risk findings because they could potentially allow remote code execution or denial-of-service attacks against applications using the vulnerable libraries. These issues should be remediated before deploying the container into production.

---

# Verification Checklist

- [x] Pulled the official Node.js image
- [x] Completed Trivy vulnerability scan
- [x] Generated JSON scan report
- [x] Reviewed scan findings
- [x] Prioritized top vulnerabilities
- [x] Documented remediation recommendations
- [x] Prepared repository for Git commit

---

# Repository Structure

```
project/
│
├── README.md
├── security_report.md
├── screenshot.png
├── node18_scan.json
└── .gitignore
```

---

# Conclusion

The security assessment revealed that the `node:18-alpine` image contains multiple known vulnerabilities, including one **Critical** and one **High** severity issue affecting the OpenSSL (`libcrypto3`) package. While the image is suitable for development, it should be updated to incorporate the latest security patches before being deployed to production. Incorporating automated vulnerability scanning into the CI/CD pipeline helps identify security risks early and supports a proactive DevSecOps approach.