<div align="center">

# 🏥 OpenMRS IT Risk Assessment — AlfredMerie Hospital
<img width="1200" height="300" alt="image" src="https://github.com/user-attachments/assets/1571c3aa-0bdd-4b06-8471-c9cf1f361f0b" />


**A structured cybersecurity & compliance risk assessment of a cloud-hosted OpenMRS EMR environment (AWS EC2 + RDS)**

![Confidential](https://img.shields.io/badge/Confidentiality-Internal%20Use%20Only-critical?style=for-the-badge)
![Overall Risk](https://img.shields.io/badge/Overall%20Risk-HIGH-orange?style=for-the-badge)
![Doc Version](https://img.shields.io/badge/Document%20Version-2.0-blue?style=for-the-badge)

![HIPAA](https://img.shields.io/badge/HIPAA-Security%20Rule-8A2BE2?style=flat-square)
![NIST CSF](https://img.shields.io/badge/NIST-CSF-2b6cb0?style=flat-square)
![ISO 27001](https://img.shields.io/badge/ISO%2FIEC-27001-0e7490?style=flat-square)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Assessment%20Complete-brightgreen?style=flat-square)

</div>

---

## 📋 Overview

This repository contains the **IT Risk Assessment of OpenMRS** deployed at **AlfredMerie Hospital**, a 500-bed regional healthcare provider serving ~200,000 patients annually. The assessment evaluates the two systems that make up the hospital's Electronic Medical Records (EMR) infrastructure:

| System | Platform | Role |
|---|---|---|
| 🖥️ OpenMRS Application Server | AWS EC2 (Ubuntu, Apache Tomcat) | Clinical workflow, business logic, web interface |
| 🗄️ OpenMRS Database | AWS RDS (MySQL) | Stores all Protected Health Information (PHI) |

📄 **[Read the full assessment →](./IT-Risk-Assessment-OpenMRS.md)**

---

## 🔑 Key Findings

| Metric | Value |
|---|---|
| Total risks identified | **9** |
| Critical risks | **4** (unauthorized access, SQL injection, unencrypted PHI in transit & at rest) |
| High risks | **5** (ransomware, instance failure, storage failure, resource exhaustion ×2) |
| Overall risk rating | 🔴 **High** |
| Potential regulatory exposure | Up to **$1.5M** in HIPAA fines |
| Estimated breach recovery cost | **$750,000+** |
| Downtime cost benchmark | **~$7,900/minute** |

---

## 🗂️ Domains Assessed

- 🔐 **Security** — unauthorized access, SQL injection, ransomware, insider misuse, unencrypted data
- ⚙️ **Availability** — instance crashes, storage failure, DoS, resource exhaustion
- 📜 **Compliance** — HIPAA misconfigurations, missing audit trails, insufficient logging
- 🚀 **Performance** — latency, connection exhaustion, scaling limits

---

## 🛡️ Frameworks Referenced

- **HIPAA Security Rule** (Technical & Administrative Safeguards)
- **NIST Cybersecurity Framework (CSF)** — Identify / Protect / Detect / Respond / Recover
- **NIST SP 800-53** — Access Control, Audit Logging, Cryptographic Protection
- **ISO/IEC 27001 Annex A** — Access Control, Cryptography, Operations Security, Business Continuity, Compliance
- **AWS Shared Responsibility Model**

---

## 🗺️ Remediation Roadmap

| Priority | Timeframe | Focus |
|---|---|---|
| 🔴 Immediate | 0–30 days | Secure EC2 access, enforce TLS/KMS encryption, mitigate SQL injection |
| 🟠 Short-Term | 30–90 days | Multi-AZ failover, Auto Scaling, ransomware protection, connection pooling |
| 🟡 Ongoing | 90+ days | Continuous monitoring (CloudWatch/GuardDuty/CloudTrail), incident response drills, staff training, governance |

---

## 📁 Repository Contents

```
├── IT-Risk-Assessment-OpenMRS.md   # Full risk assessment report (this repo's primary deliverable)
└── README.md                       # This file
```

---

## 👥 Document Control

| Role | Name |
|---|---|
| Prepared by | Augustine Ozor — IT Audit Specialist |
| Reviewed by | Jerry Ignacio — Head of Audit |
| Approved by | Dr. Noah Darko-Adjei — Chief Information Security Officer |

**Reference No.:** ITRA-OpenMRS-2025-02 · **Date:** September 2025 · **Version:** 2.0

---

<div align="center">

⚠️ **This assessment uses AlfredMerie Hospital as an illustrative case study.** Content is confidential and intended for internal / portfolio demonstration purposes only.

</div>
