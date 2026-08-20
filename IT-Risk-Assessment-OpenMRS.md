<div align="center">

# 🏥 IT Risk Assessment of OpenMRS for AlfredMerie Hospital
<svg viewBox="0 0 1200 300" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0b1f3a"/>
      <stop offset="55%" stop-color="#122c52"/>
      <stop offset="100%" stop-color="#0b1f3a"/>
    </linearGradient>
    <linearGradient id="accent" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#e3008c"/>
      <stop offset="100%" stop-color="#ff6a3d"/>
    </linearGradient>
    <radialGradient id="glow" cx="85%" cy="30%" r="65%">
      <stop offset="0%" stop-color="#1e4f8f" stop-opacity="0.55"/>
      <stop offset="100%" stop-color="#1e4f8f" stop-opacity="0"/>
    </radialGradient>
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#ffffff" stroke-opacity="0.05" stroke-width="1"/>
    </pattern>
  </defs>

  <!-- Background -->
  <rect width="1200" height="300" fill="url(#bg)"/>
  <rect width="1200" height="300" fill="url(#grid)"/>
  <rect width="1200" height="300" fill="url(#glow)"/>

  <!-- Top accent bar -->
  <rect x="0" y="0" width="1200" height="6" fill="url(#accent)"/>

  <!-- Decorative circuit-style lines suggesting cloud infrastructure -->
  <g stroke="#3a6ea5" stroke-width="1.5" fill="none" opacity="0.45">
    <path d="M 830 260 L 830 210 L 900 210 L 900 160"/>
    <path d="M 960 260 L 960 190 L 1020 190 L 1020 120"/>
    <path d="M 1080 260 L 1080 150 L 1140 150 L 1140 90"/>
    <circle cx="900" cy="160" r="4" fill="#66b3ff"/>
    <circle cx="1020" cy="120" r="4" fill="#66b3ff"/>
    <circle cx="1140" cy="90" r="4" fill="#66b3ff"/>
    <circle cx="830" cy="210" r="4" fill="#66b3ff"/>
    <circle cx="960" cy="190" r="4" fill="#66b3ff"/>
    <circle cx="1080" cy="150" r="4" fill="#66b3ff"/>
  </g>

  <!-- Shield + cross emblem -->
  <g transform="translate(78,95)">
    <path d="M55 0 L108 20 V64 C108 100 84 122 55 132 C26 122 2 100 2 64 V20 Z"
          fill="#132c52" stroke="url(#accent)" stroke-width="3"/>
    <rect x="42" y="34" width="26" height="66" rx="6" fill="#ffffff"/>
    <rect x="22" y="54" width="66" height="26" rx="6" fill="#ffffff"/>
  </g>

  <!-- Title block -->
  <g font-family="Segoe UI, Helvetica, Arial, sans-serif">
    <text x="230" y="118" font-size="46" font-weight="700" fill="#ffffff">IT Risk Assessment</text>
    <text x="230" y="158" font-size="26" font-weight="600" fill="#8fd0ff">OpenMRS Electronic Medical Records &#183; AWS EC2 &amp; RDS</text>

    <!-- divider -->
    <rect x="232" y="178" width="560" height="3" fill="url(#accent)" rx="1.5"/>

    <text x="230" y="212" font-size="20" fill="#c7d6ea">AlfredMerie Hospital &#183; Security, Availability &amp; HIPAA Compliance</text>

    <!-- Badge row -->
    <g font-size="15" font-weight="600">
      <rect x="230" y="232" width="112" height="30" rx="15" fill="#3a0a24" stroke="#e3008c" stroke-width="1"/>
      <text x="286" y="252" fill="#ff9ecf" text-anchor="middle">HIGH RISK</text>

      <rect x="352" y="232" width="90" height="30" rx="15" fill="#0d2a44" stroke="#2b6cb0" stroke-width="1"/>
      <text x="397" y="252" fill="#8fd0ff" text-anchor="middle">HIPAA</text>

      <rect x="452" y="232" width="98" height="30" rx="15" fill="#0d2a44" stroke="#2b6cb0" stroke-width="1"/>
      <text x="501" y="252" fill="#8fd0ff" text-anchor="middle">NIST CSF</text>

      <rect x="560" y="232" width="118" height="30" rx="15" fill="#0d2a44" stroke="#2b6cb0" stroke-width="1"/>
      <text x="619" y="252" fill="#8fd0ff" text-anchor="middle">ISO/IEC 27001</text>

      <rect x="688" y="232" width="80" height="30" rx="15" fill="#1a1a1a" stroke="#ff9900" stroke-width="1"/>
      <text x="728" y="252" fill="#ffb84d" text-anchor="middle">AWS</text>
    </g>
  </g>

  <!-- Bottom accent bar -->
  <rect x="0" y="294" width="1200" height="6" fill="url(#accent)"/>
</svg>

**Confidential – For Internal Use Only**
<img width="300" height="75" alt="banner (1)" src="https://github.com/user-attachments/assets/9e8813b7-5e86-4c2a-860b-8f0c3353486f" />

![Status](https://img.shields.io/badge/Status-Confidential-red)
![Risk Level](https://img.shields.io/badge/Overall%20Risk-High-orange)
![Framework](https://img.shields.io/badge/Framework-NIST%20CSF%20%7C%20HIPAA%20%7C%20ISO%2027001-blue)
![Version](https://img.shields.io/badge/Version-2.0-lightgrey)

</div>

---

| | |
|---|---|
| **Prepared by** | Augustine Ozor – IT Audit Specialist |
| **Reviewed by** | Jerry Ignacio – Head of Audit |
| **Approved by** | Dr. Noah Darko-Adjei – Chief Information Security Officer |
| **Date** | September 2025 |
| **Document Version** | 2.0 |
| **Reference No.** | ITRA-OpenMRS-2025-02 |

### Version Control

| Version | Date | Author | Changes Made |
|---|---|---|---|
| 1.0 | July 2025 | Augustine Ozor | Initial draft |
| 2.0 | September 2025 | Augustine Ozor | Updated after review |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Introduction](#2-introduction)
   - 2.1 [About AlfredMerie Hospital](#21-about-alfredmerie-hospital)
   - 2.2 [About OpenMRS](#22-about-openmrs)
   - 2.3 [Technology Environment](#23-technology-environment)
   - 2.4 [System Architecture Overview](#24-system-architecture-overview)
   - 2.5 [Risk Context](#25-risk-context)
3. [Assessment Objectives](#3-assessment-objectives)
   - 3.1 [Strategic Objectives](#31-strategic-objectives)
   - 3.2 [Tactical Objectives](#32-tactical-objectives)
   - 3.3 [Operational Objectives](#33-operational-objectives)
   - 3.4 [AWS Shared Responsibility Model](#34-alignment-to-aws-shared-responsibility-model)
   - 3.5 [Outcome of Objectives](#35-outcome-of-objectives)
4. [Scope of Assessment](#4-scope-of-assessment)
   - 4.1 [Systems in Scope](#41-systems-in-scope)
   - 4.2 [Domains of Risk Considered](#42-domains-of-risk-considered)
   - 4.3 [Inclusions](#43-inclusions)
   - 4.4 [Exclusions](#44-exclusions)
   - 4.5 [Shared Responsibility Clarification](#45-shared-responsibility-clarification)
   - 4.6 [OpenMRS Architecture Diagram](#46-openmrs-architecture-diagram-check-appendix-a)
5. [System 1: OpenMRS EC2 Application Server](#5-system-1-openmrs-ec2-application-server)
6. [System 2: AWS RDS Database](#6-system-2-aws-rds-database-for-openmrs)
7. [Combined Risk Evaluation](#7-combined-risk-evaluation)
8. [Recommendations](#8-recommendations)
9. [Conclusion](#9-conclusion)
10. [Appendices](#10-appendices)

---

## 1. Executive Summary

This report presents a comprehensive IT Risk Assessment for AlfredMerie Hospital's **Electronic Medical Records (EMR) infrastructure**, which consists of two mission-critical systems:

1. The **OpenMRS Application Server** hosted on Amazon EC2.
2. The **AWS Relational Database Service (RDS) for MySQL**, which stores all Protected Health Information (PHI).

Both systems form the backbone of AlfredMerie's healthcare delivery, and their confidentiality, integrity, and availability are essential for patient safety, operational continuity, and regulatory compliance.

### Key Findings

- A total of **9 major risks** were identified:
  - **4 Critical Risks** (e.g., unauthorized access, SQL injection, unencrypted PHI in transit and at rest).
  - **5 High Risks** (e.g., ransomware, instance failure, storage failure, resource exhaustion).
- Risks span across **security, availability, compliance, and performance domains**.
- Without remediation, potential consequences include:
  - **Patient Care Disruption:** >24 hours downtime halting patient admissions and treatment.
  - **Data Breaches:** Exposure of PHI could lead to regulatory fines of up to **$1.5M** under HIPAA.
  - **Reputation Damage:** Loss of patient trust and public credibility.
  - **Financial Impact:** Recovery costs exceeding **$750,000** in forensic investigations, legal fees, and system restoration.

### Business Impact

Healthcare delivery is time-sensitive and data-dependent. Risks in the EMR environment translate directly into clinical and financial impacts.

- **Clinical Risk:** Physicians depend on OpenMRS for treatment decisions. Downtime delays diagnosis, increases error rates, and directly endangers patients.
- **Regulatory Risk:** HIPAA non-compliance could result in civil monetary penalties ($100–$50,000 per violation), class-action lawsuits, and loss of accreditation.
- **Operational Risk:** Unplanned downtime costs an estimated $7,900 per minute for hospitals (based on industry benchmarks). For AlfredMerie, even a 4-hour outage equates to $1.9M in lost productivity and treatment delays.
- **Reputational Risk:** Data breaches in healthcare typically take 280 days to identify and contain. A breach would cause patient attrition, negative media coverage, and erosion of community trust.

### Prioritized Risk Landscape

Risks are mapped in a heat map visualization (see [Appendix B](#appendix-b-risk-matrices-and-heat-maps)), which reveals clustering in the high-likelihood/high-impact quadrant. This concentration signals that multiple risks require immediate executive-level intervention.

**Critical Risks:**
- Unauthorized access to EC2 (OEC201)
- Unencrypted PHI in transit (OEC204)
- SQL Injection (RDS301)
- Unencrypted PHI at rest (RDS304)

**High Risks:**
- Ransomware (OEC202)
- Instance failure (OEC203)
- Storage failure (RDS303)
- Resource exhaustion (OEC205 & RDS305)

### Strategic Recommendations

**Immediate (0–30 Days):**
- Enable TLS 1.2+ and AWS KMS encryption for PHI.
- Restrict EC2 SSH and RDS access using least privilege and MFA.
- Ensure RDS is not publicly accessible.

**Short-Term (30–90 Days):**
- Implement Multi-AZ failover for RDS and Auto Scaling for EC2.
- Conduct secure code reviews of OpenMRS for SQL injection vulnerabilities.
- Establish host-based intrusion detection on EC2.

**Ongoing (Quarterly):**
- Perform disaster recovery tests.
- Enable continuous monitoring (CloudWatch, GuardDuty, Macie).
- Conduct staff security awareness training.

### Executive Takeaway

This assessment confirms that AlfredMerie's EMR environment is at **High Risk**. However, with proactive implementation of the recommended strategies, the hospital can prevent catastrophic data breaches, ensure uninterrupted patient care, and maintain full HIPAA compliance. The hospital's leadership must treat these findings as a strategic priority to protect both patients and the organization's future.

---

## 2. Introduction

### 2.1 About AlfredMerie Hospital

AlfredMerie Hospital is a regional 500-bed healthcare provider located in a semi-urban setting. The hospital serves approximately 200,000 patients annually, with a workforce of more than 1,200 healthcare professionals, 200 administrative staff, and 80 IT personnel.

The hospital's mission is to deliver accessible, high-quality, and technology-enabled healthcare. Given the scale of operations, the hospital relies heavily on digital platforms for clinical decision-making, patient management, and compliance reporting.

**Operational Context**

- **Departments Served by EMR:** Emergency, Outpatient, Inpatient, Pharmacy, Radiology, Pathology, and Administration.
- **Clinical Dependence:** All prescriptions, diagnostics, and treatment decisions flow through OpenMRS.
- **Data Volume:** The hospital generates approximately 25,000 clinical records per month, with an estimated 3 TB of PHI stored annually.
- **Regulatory Obligations:** As a healthcare provider, AlfredMerie must comply with HIPAA, ISO/IEC 27001, and national data protection laws.

Any system downtime or data compromise directly impacts patient safety and the hospital's legal standing.

### 2.2 About OpenMRS

OpenMRS (Open Medical Record System) is an open-source, enterprise-grade EMR platform initially developed in 2004 and widely adopted in developing and mid-sized healthcare systems worldwide. Its community-driven model ensures affordability and flexibility but introduces risks tied to open-source software management.

**Why AlfredMerie Adopted OpenMRS**

- **Cost-Effective:** Avoids high licensing fees of proprietary EMR systems.
- **Scalable:** Can grow with patient volume and departmental needs.
- **Customizable:** Supports modular extensions (e.g., lab integration, pharmacy tracking).
- **Community Support:** Thousands of contributors worldwide provide code updates and modules.

**Core Functions at AlfredMerie**

1. **Centralized Patient Records:** A single digital record for each patient (demographics, history, visits, labs).
2. **Clinical Workflow Management:** Recording diagnoses, prescriptions, and lab results in real-time.
3. **Decision Support:** Point-of-care data improves diagnostic accuracy and reduces treatment errors.
4. **Scheduling & Reporting:** Supports operational efficiency and compliance with reporting standards.
5. **Research & Public Health:** Anonymized datasets support research studies and outbreak monitoring.

### 2.3 Technology Environment

The OpenMRS system at AlfredMerie is implemented in a cloud-first architecture to support scalability and resilience.

- **Application Layer:**
  - Hosted on AWS EC2 (Ubuntu Linux).
  - Middleware: Apache Tomcat + Java Runtime Environment (JRE).
  - Accessible to clinicians via secure web interface (HTTPS).
- **Data Layer:**
  - AWS RDS for MySQL hosts all PHI.
  - Automated backups and snapshots enabled.
  - Storage encrypted (KMS planned but not fully implemented).
- **Supporting AWS Services:**
  - CloudWatch: Monitoring CPU, memory, disk usage.
  - IAM: Role-based access control.
  - VPC & Security Groups: Network segmentation and firewall rules.

### 2.4 System Architecture Overview

Below is a high-level description of the hospital's EMR architecture:

1. **User Access:** Clinicians connect via hospital intranet and VPN when remote.
2. **Application Server (EC2):** Handles requests, authentication, business logic.
3. **Database (RDS):** Stores structured PHI records.
4. **Security Layers:** Security Groups, IAM policies, encryption (TLS).
5. **Monitoring:** Logs and metrics captured in CloudWatch and CloudTrail.

### 2.5 Risk Context

Healthcare systems are increasingly targeted by cybercriminals due to the high value of PHI. On the black market, medical records fetch 10–20 times more than credit card data. For AlfredMerie, this means:

- **High Threat Landscape:** Likelihood of attack is "Almost Certain."
- **High Consequence Environment:** Any breach is catastrophic (life-threatening impact + regulatory fines).
- **High Operational Dependence:** No EMR access = halted hospital operations.

This context underscores why a formal IT Risk Assessment is necessary and why leadership must prioritize cybersecurity investment alongside clinical services.

---

## 3. Assessment Objectives

The primary objective of this assessment is to identify, evaluate, and mitigate risks to AlfredMerie Hospital's EMR environment, ensuring continuity of patient care, regulatory compliance, and resilience against cyber threats.

These objectives are categorized as Strategic, Tactical, and Operational, ensuring alignment from executive priorities down to technical implementation.

### 3.1 Strategic Objectives

These objectives reflect the hospital's long-term vision and regulatory obligations.

- **Protect Patient Safety:** Ensure that EMR systems are always available to clinicians, as delays or outages may endanger patient lives.
- **Maintain HIPAA Compliance:** Safeguard PHI in compliance with the HIPAA Security Rule, covering administrative, technical, and physical safeguards.
- **Reinforce Trust & Reputation:** Protect AlfredMerie Hospital's brand and credibility by demonstrating robust cybersecurity governance to patients, regulators, and insurers.
- **Adopt Industry Standards:** Align with NIST Cybersecurity Framework (CSF) and ISO/IEC 27001 to maintain globally recognized security maturity.
- **Support Scalability & Growth:** Ensure that risk management practices evolve with the hospital's expansion, supporting new departments, increased patient loads, and research initiatives.

### 3.2 Tactical Objectives

These objectives provide a focused approach for IT and security teams.

- **Identify Threats & Vulnerabilities:** Use structured methodologies to analyze risks across EC2 and RDS, including technical misconfigurations, external threats, and insider risks.
- **Risk Prioritization:** Apply a likelihood × impact model to score risks, classify them (Low, Medium, High, Critical), and allocate resources accordingly.
- **Framework Mapping:**
  - **HIPAA:** Map risks to HIPAA safeguards (e.g., access controls, audit logs, encryption).
  - **NIST CSF:** Organize risks and mitigations under Identify, Protect, Detect, Respond, Recover.
  - **ISO/IEC 27001:** Document alignment with Annex A controls (e.g., access management, cryptography, resilience).
- **Risk Ownership:** Assign accountability (IT Security, Database Administrators, System Engineers) to ensure proper governance.

### 3.3 Operational Objectives

These objectives translate into day-to-day actions and processes.

- **Continuous Monitoring:** Ensure logs, alerts, and metrics from AWS CloudWatch, CloudTrail, and GuardDuty are actively monitored.
- **Secure Configuration Management:** Harden EC2 and RDS environments, applying CIS Benchmarks for AWS and Linux.
- **Patch Management:** Implement routine OS and application patch cycles, reducing exposure to zero-day vulnerabilities.
- **Incident Response Preparedness:** Establish incident response playbooks for ransomware, SQL injection, unauthorized access, and system outages.
- **Business Continuity Planning:** Validate backup and disaster recovery mechanisms through quarterly failover testing.

### 3.4 Alignment to AWS Shared Responsibility Model

As AlfredMerie's EMR is deployed on AWS, responsibilities are shared:

| Responsibility Area | AWS Responsibility | Hospital Responsibility |
|---|---|---|
| Physical Security | Secure AWS data centers (guards, surveillance, hardware maintenance) | Not applicable |
| Infrastructure | Manage global backbone, regions, availability zones, power, cooling, networking | Not applicable |
| Virtualization Layer | Secure and maintain hypervisor | Not applicable |
| Operating System | Not applicable | OS patching, configuration hardening, vulnerability management |
| Application Security | Not applicable | Secure OpenMRS code, apply updates, harden web/app servers |
| Data Protection | Underlying storage durability and availability | Encrypt PHI, enforce TLS, manage access keys, perform backups |
| Identity & Access | Provide IAM infrastructure | Configure IAM roles, enable MFA, enforce least privilege, conduct access reviews |
| Compliance | Maintain AWS compliance certifications (e.g., SOC 2, HIPAA, ISO 27001) | Ensure HIPAA compliance for workloads, perform audits, implement security policies |

### 3.5 Outcome of Objectives

By achieving these objectives, AlfredMerie Hospital will:

- Mitigate high-priority risks (e.g., unauthorized access, SQL injection).
- Strengthen resilience against outages and cyberattacks.
- Ensure compliance with HIPAA, NIST, and ISO standards.
- Support long-term digital transformation with a secure EMR foundation.

---

## 4. Scope of Assessment

This risk assessment focuses on two core IT assets that underpin AlfredMerie Hospital's EMR infrastructure: the OpenMRS Application Server (AWS EC2) and the AWS RDS Database (MySQL).

The scope has been carefully defined to ensure comprehensive coverage of critical systems, while excluding components managed by AWS or unrelated third-party systems.

### 4.1 Systems in Scope

**1. OpenMRS Application Server (AWS EC2)**
- **Operating System:** Ubuntu Linux (patched bi-weekly).
- **Middleware:** Apache Tomcat, Java Runtime Environment.
- **Role:** Hosts OpenMRS application logic, business workflows, and web interface.
- **Access:** Via HTTPS by clinicians, staff, and administrators.
- **Key Dependencies:** IAM roles, VPC networking, and AWS Security Groups.

**2. OpenMRS Database (AWS RDS – MySQL)**
- **Type:** Managed relational database (MySQL).
- **Role:** Stores all Protected Health Information (PHI) and clinical records.
- **Security:** Encrypted in transit; at-rest encryption (KMS) pending enforcement.
- **Key Dependencies:** RDS parameter groups, snapshots, backups, Multi-AZ replication.

### 4.2 Domains of Risk Considered

The assessment evaluated risks across four critical domains:

- **Security Risks:** Unauthorized access, SQL injection, ransomware, insider misuse, unencrypted data.
- **Availability Risks:** Instance crashes, database outages, DoS attacks, storage failures, resource exhaustion.
- **Compliance Risks:** Misconfigurations leading to HIPAA violations, missing audit trails, insufficient logging.
- **Performance Risks:** Application latency, database connection exhaustion, inefficient scaling during peak loads.

### 4.3 Inclusions

This assessment includes:

- **Application Security:** OpenMRS source code vulnerabilities (e.g., SQL injection).
- **Infrastructure Security:** EC2 hardening, SSH access controls, IAM roles.
- **Network Security:** Security Group configurations, private/public exposure of RDS.
- **Data Security:** PHI encryption in transit (TLS) and at rest (KMS).
- **High Availability & Resilience:** Auto Scaling Groups, Multi-AZ deployments, backup strategies.
- **Monitoring & Detection:** Use of CloudWatch, GuardDuty, and CloudTrail for alerts and forensic analysis.
- **Human Factors:** Risks from insider misuse, weak credentials, or untrained staff.

### 4.4 Exclusions

To maintain focus and avoid redundancy, the following areas are explicitly excluded:

- **Physical Security:** AWS data centers' physical security measures (locks, guards, power, cooling). These fall under AWS's responsibility.
- **AWS Global Infrastructure:** Networking backbone, availability zones, and hypervisor security.
- **Peripheral Systems:** HR systems, billing systems, imaging platforms, and third-party SaaS applications not integrated into OpenMRS.
- **End-User Devices:** Security of laptops, desktops, and mobile devices used by clinicians, which are covered under a separate endpoint management policy.

### 4.5 Shared Responsibility Clarification

Under the AWS Shared Responsibility Model, responsibilities are divided:

- **AWS Responsibilities:**
  - Physical infrastructure, power, and cooling.
  - Security of hypervisors, physical servers, and global backbone.
  - Availability and durability guarantee of AWS services.
- **AlfredMerie Hospital Responsibilities:**
  - Securing operating systems, applications, and data.
  - Implementing encryption, patching, and monitoring.
  - Managing IAM roles, access policies, and logging.
  - Ensuring HIPAA compliance and risk governance.

This distinction is critical: while AWS provides a secure infrastructure *of* the cloud, AlfredMerie must secure workloads *in* the cloud.

### 4.6 OpenMRS Architecture Diagram (Check Appendix A)

The scope can be visualized as:

- **Inside Scope:** EC2 → Application Layer → RDS Database → Security Configurations → Monitoring & Backups.
- **Outside Scope:** AWS data center physical security, non-OpenMRS applications, and endpoint devices.

---

## 5. System 1: OpenMRS EC2 Application Server

### 5.1 System Description

The OpenMRS Application Server is hosted on an Amazon Elastic Compute Cloud (EC2) instance within AlfredMerie Hospital's AWS environment. It serves as the entry point for all clinicians and staff who interact with patient medical records.

**Key Technical Details**

- **Operating System:** Ubuntu Linux (patched bi-weekly, though gaps exist).
- **Middleware:** Apache Tomcat (Java Servlet Container), Java Runtime Environment (JRE).
- **Application Layer:** OpenMRS (web-based EMR).
- **Access Control:** Staff log in over HTTPS; admin access via SSH.
- **Hosting Environment:** AWS VPC with Security Groups for ingress/egress rules.

**System Functions**

- Executes business logic (patient registration, diagnosis entry, order management).
- Processes clinician requests and presents data from the RDS database.
- Provides audit logging and reporting capabilities (though limited by default configuration).
- Interfaces with other hospital systems (lab, pharmacy).

**Dependency:** The EC2 instance is a **single point of access**: if compromised or unavailable, hospital-wide access to patient data is blocked.

### 5.2 Purpose in Hospital Context

The EC2 server is mission-critical because it is the only interface clinicians use to:

- Record patient encounters, diagnoses, prescriptions.
- Access longitudinal patient history at the point of care.
- Generate reports for hospital management and regulators.

If unavailable:
- Emergency departments cannot admit patients.
- Physicians lack access to medical history.
- Pharmacy workflows halt due to missing prescriptions.

**Business Impact:** Even one hour of downtime directly delays treatment, reduces hospital throughput, and risks life-threatening errors.

### 5.3 Risk Identification

A structured analysis identified risks across security, availability, compliance, and performance domains.

**Security Risks**
- **Unauthorized SSH Access (OEC201):** Attackers may brute-force or exploit weak SSH configurations.
- **Ransomware Infection (OEC202):** Malware encrypting system/application files.
- **Web Exploits:** OpenMRS susceptible to XSS or injection vulnerabilities.
- **Insider Threats:** Admins misusing root privileges.

**Availability Risks**
- **Instance Failure (OEC203):** Hardware/OS crashes cause downtime.
- **DoS Attack:** Exhausting system resources via traffic floods.
- **Single Point of Failure:** No secondary application server for redundancy.

**Compliance Risks**
- **Unencrypted PHI in Transit (OEC204):** Lack of enforced TLS exposes PHI.
- **Incomplete Audit Logs:** Limited logging may fail HIPAA audit requirements.

**Performance Risks**
- **CPU/Memory Exhaustion (OEC205):** Peaks during outpatient rush hours.
- **Inefficient Scaling:** Lack of Auto Scaling means resource bottlenecks.

### 5.4 Risk Matrix (Visual)

A risk matrix heat map ([Appendix B](#appendix-b-risk-matrices-and-heat-maps)) shows:

- **Critical Risks:** OEC201 (Unauthorized Access), OEC204 (Unencrypted PHI).
- **High Risks:** OEC202 (Ransomware), OEC203 (Instance Failure), OEC205 (Resource Exhaustion).

### 5.5 Risk Register (EC2)

| Risk ID | Description | Threat Actor | Attack Vector | Impact | Likelihood | Risk Level | Mitigation Strategy | Residual Risk |
|---|---|---|---|---|---|---|---|---|
| OEC201 | Unauthorized root access | External attacker | Brute-force SSH, leaked keys | 5 | 4 | **Critical** | SSH key pairs, IP whitelisting, MFA, patching | Medium |
| OEC202 | Ransomware infection | External attacker / insider | Malicious email, infected USB, software exploit | 5 | 3 | High | Host IDS, backups, restricted file perms | Medium |
| OEC203 | Instance failure | System / AWS infra | Hardware fault, OS crash | 5 | 3 | High | Auto Scaling, Multi-AZ failover | Low |
| OEC204 | PHI unencrypted in transit | Man-in-the-middle | Intercepting HTTP traffic | 5 | 4 | **Critical** | Enforce TLS 1.2+, HSTS | Low |
| OEC205 | CPU exhaustion | External attacker (DoS) / heavy usage | DoS attack, peak clinical hours | 4 | 3 | High | Auto Scaling, CloudWatch alerts | Low |

### 5.6 Mitigation Strategies

**Access Control**
- Implement least privilege for all IAM users.
- Require multi-factor authentication (MFA) for SSH and AWS Console.
- Restrict SSH to whitelisted hospital IP addresses.
- Automate account review and disable inactive users.

**System Hardening & Patching**
- Enforce CIS Benchmark for Ubuntu.
- Schedule weekly vulnerability scans with tools like Amazon Inspector.
- Automate patch management using AWS Systems Manager (SSM).

**High Availability & Resilience**
- Place EC2 in Auto Scaling Groups with Elastic Load Balancer (ELB).
- Deploy across multiple AWS Availability Zones.
- Maintain an AMI backup image for quick restoration.

**Encryption & Compliance**
- Enforce TLS 1.2+ for HTTPS and disable insecure ciphers.
- Deploy AWS Certificate Manager for automated certificate renewals.
- Enable detailed CloudTrail logging for compliance audits.

**Monitoring & Detection**
- CloudWatch Alarms: Monitor CPU/memory thresholds.
- GuardDuty: Detect anomalous login attempts or port scans.
- CloudTrail: Log API activity for forensic analysis.
- SNS Alerts: Notify IT team on threshold breaches.

**Incident Response & Recovery**
- Maintain a playbook for ransomware attacks.
- Conduct tabletop exercises quarterly with IT/security staff.
- Test EC2 restoration from AMI snapshots.

### 5.7 Alignment to Frameworks

- **HIPAA:** Technical safeguards (access control, encryption, audit logs).
- **NIST CSF:**
  - Identify: Asset management of EC2.
  - Protect: Encryption, IAM, patches.
  - Detect: CloudWatch + GuardDuty.
  - Respond: Incident playbooks.
  - Recover: Auto Scaling, backups.
- **ISO/IEC 27001 Annex A:** A.9 (Access Control), A.12 (Operations Security), A.18 (Compliance).

---

## 6. System 2: AWS RDS Database for OpenMRS

### 6.1 System Description

The AWS RDS (Relational Database Service) for MySQL is the data persistence layer for OpenMRS. It stores all Protected Health Information (PHI), including patient demographics, clinical notes, prescriptions, lab results, and billing data.

**Key Technical Details**

- **Database Engine:** MySQL (version 8.0).
- **Hosting:** AWS-managed RDS instance in a VPC subnet.
- **Storage:** General Purpose SSD (gp3) with automated backups enabled.
- **Backup Policy:** Daily snapshots, 7-day retention; point-in-time recovery enabled.
- **Encryption:** In-transit via TLS enabled; at-rest encryption (AWS KMS) not consistently applied.
- **Replication:** Multi-AZ deployment planned but not yet active.

**Critical Role**
- Acts as the single source of truth for patient data.
- Serves real-time queries from the EC2 application server.
- Generates reports for compliance, billing, and public health.

Any data breach, corruption, or prolonged outage directly affects patient safety, operational efficiency, and compliance posture.

### 6.2 Purpose in Hospital Context

The RDS database is indispensable for AlfredMerie Hospital's operations:

- **Clinical Dependence:** Every patient encounter is logged in real-time into the database.
- **Continuity of Care:** Longitudinal patient history (allergies, chronic conditions) is preserved here.
- **Compliance:** Audit logs and reporting requirements (HIPAA, local regulators) rely on accurate DB records.
- **Data Recovery:** Without secure RDS backups, catastrophic loss of PHI is possible.

**Business Impact:** Database failure results in complete loss of clinical access, halting diagnosis, treatment, and medication dispensing.

### 6.3 Risk Identification

A structured assessment identified risks across security, availability, compliance, and performance domains.

**Security Risks**
- **SQL Injection (RDS301):** Application vulnerabilities could allow attackers to execute unauthorized queries.
- **Unauthorized Public Access (RDS302):** Misconfiguration exposing DB to the internet.
- **Unencrypted Snapshots (RDS304):** PHI stored unencrypted in RDS snapshots.
- **Insider Misuse:** Database administrators abusing privileges.

**Availability Risks**
- **Storage Failure (RDS303):** Underlying AWS storage failure leading to data loss.
- **Multi-AZ Absence:** Lack of automated failover increases downtime risk.
- **Accidental Deletion:** Human error causing schema or data deletion.

**Compliance Risks**
- **Unencrypted Data at Rest (RDS304):** HIPAA violation if PHI is stored unencrypted.
- **Insufficient Audit Logging:** Limited logging hampers forensic readiness.

**Performance Risks**
- **Connection Exhaustion (RDS305):** Application opens too many concurrent DB sessions.
- **Query Latency:** Poorly optimized queries degrading response time.
- **Scaling Limits:** Single RDS instance may not handle future patient volume growth.

### 6.4 Risk Matrix

The RDS Risk Heat Map ([Appendix B](#appendix-b-risk-matrices-and-heat-maps)) shows:

- **Critical Risks:** RDS301 (SQL Injection), RDS304 (Unencrypted Data at Rest).
- **High Risks:** RDS302 (Public DB Access), RDS303 (Storage Failure), RDS305 (Connection Exhaustion).

### 6.5 Risk Register (RDS)

| Risk ID | Description | Threat Actor | Attack Vector | Impact | Likelihood | Risk Level | Mitigation Strategy | Residual Risk |
|---|---|---|---|---|---|---|---|---|
| RDS301 | SQL Injection | Malicious user | Exploiting vulnerable web inputs | 5 | 4 | **Critical** | Parameterized queries, WAF, least privilege | Medium |
| RDS302 | Public access to DB | External attacker | Internet-exposed endpoint | 5 | 3 | High | Private-only SG rules, VPC isolation | Low |
| RDS303 | Storage failure | AWS infra fault | Disk subsystem failure | 5 | 2 | High | Multi-AZ failover, automated backups | Low |
| RDS304 | Unencrypted PHI at rest | Insider / attacker | Reading snapshots | 5 | 4 | **Critical** | AWS KMS encryption, key rotation | Low |
| RDS305 | Connection exhaustion | Heavy usage / attacker | DoS, unpooled connections | 4 | 3 | High | Connection pooling, query optimization | Low |

### 6.6 Mitigation Strategies

**Secure Configuration**
- Ensure RDS is not publicly accessible.
- Restrict inbound traffic to the OpenMRS EC2 only.
- Implement AWS Database Subnet Groups with private-only endpoints.

**Encryption**
- Enforce encryption at rest (AWS KMS) for all PHI.
- Rotate keys periodically, following least privilege KMS policies.
- Mandate TLS 1.2+ for all connections.

**High Availability & Resilience**
- Deploy RDS in Multi-AZ mode with synchronous replication.
- Enable automated backups with at least 30-day retention.
- Regularly test point-in-time recovery scenarios.

**Application Hardening**
- Fix application code to use parameterized queries (prepared statements).
- Implement Web Application Firewall (AWS WAF) to block SQL injection payloads.
- Enforce least privilege DB roles (separate admin and user accounts).

**Performance Tuning**
- Enable RDS Performance Insights for query optimization.
- Configure connection pooling in OpenMRS application (Tomcat).
- Monitor query latency and connection usage via CloudWatch.

**Monitoring & Audit**
- Enable enhanced RDS logging (slow query logs, error logs).
- Store logs in CloudWatch Logs for long-term analysis.
- Set SNS alerts for anomalies (e.g., unexpected snapshot creation).

### 6.7 Threat Scenarios

1. **SQL Injection Breach**
   - Attacker injects malicious SQL via OpenMRS login page.
   - PHI is exfiltrated, resulting in a HIPAA reportable breach.
2. **Public Access Misconfiguration**
   - RDS instance mistakenly set to "Publicly Accessible = Yes."
   - External attacker brute-forces DB credentials.
3. **Snapshot Theft**
   - Insider exports an unencrypted RDS snapshot to another AWS account.
   - PHI is stolen, with no ability to revoke access.
4. **DoS via Connection Exhaustion**
   - Application opens thousands of DB connections during a patient surge.
   - RDS becomes unresponsive, halting clinical workflows.

### 6.8 Framework Alignment

- **HIPAA Security Rule:**
  - Technical Safeguards: Encryption, access control, audit logs.
  - Administrative Safeguards: Backup policies, key management.
- **NIST SP 800-53:** AC-2 (Access Control), AU-2 (Audit Logging), SC-13 (Cryptographic Protection).
- **ISO/IEC 27001 Annex A:** A.9 (Access Management), A.12 (Operations Security), A.17 (Business Continuity).

---

## 7. Combined Risk Evaluation

The assessment of AlfredMerie Hospital's OpenMRS EC2 Application Server and AWS RDS Database highlights that while risks can be categorized at the system level, the true threat landscape emerges when evaluating the interdependencies between both systems.

### 7.1 Overall Risk Posture

- **Risk Rating:** Overall risk for the EMR environment is assessed as **High**.
- **Critical Dependency:** The EC2 application and RDS database are interdependent. A compromise in one layer can cause cascading failures across the other.
- **Business Sensitivity:** Because these systems underpin core clinical operations, downtime or breach leads directly to patient safety concerns.

### 7.2 Integrated Risk Heat Map

When combining EC2 and RDS risks, the heat map visualization ([Appendix B](#appendix-b-risk-matrices-and-heat-maps)) shows:

- **4 Critical Risks** clustered in the "Almost Certain / Critical Impact" quadrant: OEC201, OEC204, RDS301, RDS304.
- **5 High Risks** spread across "Likely / High Impact" zones: OEC202, OEC203, OEC205, RDS302, RDS305.

The distribution shows a concentration of risks in the high-likelihood/high-impact zones, indicating that AlfredMerie's EMR is a prime target with critical vulnerabilities.

### 7.3 Cascading Failure Scenarios

Because of the tight coupling between EC2 and RDS, risks often compound rather than act in isolation. Examples:

1. **Unauthorized Access + SQL Injection**
   - Attacker compromises EC2 (OEC201) → escalates into DB layer via SQL Injection (RDS301).
   - **Result:** Complete PHI breach, regulatory reporting obligations, patient trust erosion.
2. **Encryption Gaps in Transit + Storage**
   - Lack of TLS on EC2 (OEC204) + unencrypted DB at rest (RDS304).
   - **Result:** PHI compromised both in transit and storage. HIPAA violations + severe reputational damage.
3. **System Downtime Chain Reaction**
   - EC2 Instance Failure (OEC203) triggers application outage; concurrent RDS storage failure (RDS303) results in data inaccessibility.
   - **Result:** Hospital operations halted for hours/days, with life-threatening consequences.
4. **Resource Exhaustion Amplified by Usage Surge**
   - Peak patient volume causes EC2 CPU exhaustion (OEC205) + simultaneous DB connection exhaustion (RDS305).
   - **Result:** Application unresponsive at the busiest time, affecting hundreds of patients simultaneously.

### 7.4 Top 10 Enterprise-Level Risks

1. Unauthorized Access to EC2 (OEC201)
2. SQL Injection Attacks on RDS (RDS301)
3. PHI Unencrypted in Transit (OEC204)
4. PHI Unencrypted at Rest (RDS304)
5. Ransomware on EC2 (OEC202)
6. Instance Failure (OEC203)
7. Publicly Accessible RDS (RDS302)
8. Storage Failure in RDS (RDS303)
9. Resource Exhaustion in EC2 (OEC205)
10. DB Connection Exhaustion in RDS (RDS305)

**Observation:**
- **Data Breach Risks** (OEC201, RDS301, OEC204, RDS304) dominate the top tier.
- **Availability Risks** (OEC203, RDS303, OEC205, RDS305) form the second tier.
- **Ransomware** remains a cross-cutting risk, affecting both data integrity and availability.

### 7.5 Risk Evaluation Summary

- **Overall Risk Level:** High.
- **Critical Risks:** Require immediate action (0–30 days).
- **High Risks:** Address within 30–90 days.
- **Residual Risks:** Will remain but must be mitigated via defense-in-depth.

The evaluation underscores the need for coordinated mitigation: securing both EC2 and RDS together rather than treating them in isolation.

---

## 8. Recommendations

The risk assessment highlights that AlfredMerie Hospital's OpenMRS EMR environment carries High residual risk across both the EC2 application and RDS database. To mitigate these risks effectively, recommendations are grouped into Immediate, Short-Term, and Ongoing Measures, mapped to regulatory and industry frameworks.

### 8.1 Immediate (0–30 Days)

**1. Secure EC2 Access (OEC201)**
- Enforce MFA on all administrative accounts.
- Restrict SSH access to hospital IP ranges only.
- Disable password logins; use SSH key pairs exclusively.
- Rotate all existing keys and credentials.
- *Frameworks:* HIPAA 164.312(a)(1); NIST CSF PR.AC-1; ISO 27001 A.9

**2. Enforce Encryption in Transit and at Rest (OEC204, RDS304)**
- Configure TLS 1.2+ for all EC2-DB communications.
- Enable AWS KMS encryption for all RDS instances and snapshots.
- Disable any legacy cipher suites.
- *Frameworks:* HIPAA 164.312(e)(1); NIST CSF PR.DS-2; ISO 27001 A.10

**3. Mitigate SQL Injection (RDS301)**
- Implement parameterized queries in OpenMRS.
- Apply a Web Application Firewall (AWS WAF) to filter malicious inputs.
- Conduct code review of OpenMRS modules.
- *Frameworks:* HIPAA 164.308(a)(8); NIST CSF PR.IP-12; ISO 27001 A.14

### 8.2 Short-Term (30–90 Days)

**4. High Availability & Resilience (OEC203, RDS303)**
- Deploy EC2 Auto Scaling Group behind Elastic Load Balancer.
- Enable RDS Multi-AZ deployment with synchronous replication.
- Regularly test failover to ensure operational readiness.
- *Frameworks:* HIPAA 164.308(a)(7)(ii)(C); NIST CSF ID.BE-5; ISO 27001 A.17

**5. Ransomware Protection (OEC202)**
- Deploy host-based intrusion detection (e.g. AWS Inspector).
- Enforce least privilege on system-level file permissions.
- Maintain immutable S3 backups of critical application data.
- *Frameworks:* HIPAA 164.308(a)(1)(ii)(B); NIST CSF DE.CM-7; ISO 27001 A.12.2

**6. Connection & Resource Management (OEC205, RDS305)**
- Enable connection pooling in OpenMRS application.
- Monitor CPU and DB session thresholds with CloudWatch.
- Auto-scale EC2 instances to handle peak load.
- *Frameworks:* HIPAA 164.308(a)(5)(ii)(B); NIST CSF PR.DS-4; ISO 27001 A.12.1.3

### 8.3 Ongoing (90 Days and Beyond)

**7. Comprehensive Monitoring & Alerts**
- Enable GuardDuty for anomaly detection.
- Stream CloudTrail logs to SIEM for analysis.
- Configure SNS notifications for critical alerts.
- *Frameworks:* HIPAA 164.312(b); NIST CSF DE.CM-1; ISO 27001 A.12.4

**8. Incident Response Program**
- Develop an Incident Response Plan (IRP) covering ransomware, SQL injection, and DoS attacks.
- Train IT staff in quarterly tabletop exercises.
- Maintain forensic readiness (log retention, chain of custody).
- *Frameworks:* HIPAA 164.308(a)(6)(ii); NIST CSF RS.RP-1; ISO 27001 A.16

**9. Staff Training & Awareness**
- Conduct security awareness programs for clinicians and IT staff.
- Train admins on secure AWS management practices.
- Simulate phishing/ransomware campaigns to test resilience.
- *Frameworks:* HIPAA 164.308(a)(5)(i); NIST CSF PR.AT-1; ISO 27001 A.7.2

**10. Governance & Continuous Improvement**
- Adopt NIST CSF as a governance framework.
- Conduct annual ISO/IEC 27001 internal audits.
- Maintain a risk register updated quarterly.
- *Frameworks:* HIPAA 164.308(a)(8); NIST CSF ID.GV-3; ISO 27001 A.18

### 8.4 Recommendation Roadmap Summary

| Priority | Recommendation | Timeframe |
|---|---|---|
| Immediate | Secure EC2 Access, Enforce Encryption, Mitigate SQL Injection | 0–30 Days |
| Short-Term | Deploy HA/Resilience, Strengthen Ransomware Protection, Resource/Connection Management | 30–90 Days |
| Ongoing | Monitoring & Alerts, Incident Response, Staff Training, Governance | 90+ Days |

### 8.5 Executive Message

By following this roadmap, AlfredMerie Hospital will:

- Dramatically reduce PHI breach likelihood.
- Enhance resilience against downtime and ransomware.
- Demonstrate compliance with HIPAA, NIST CSF, and ISO 27001.
- Future-proof its EMR environment for scaling patient loads and regulatory scrutiny.

---

## 9. Conclusion

This IT Risk Assessment of AlfredMerie Hospital's OpenMRS Electronic Medical Records (EMR) system reveals a clear picture: while the adoption of OpenMRS on AWS provides scalability, cost savings, and flexibility, it also introduces significant security, availability, compliance, and performance risks.

### 9.1 Executive Summary of Findings

- **Overall Risk Level:** High.
- **Critical Risks Identified:** Unauthorized EC2 access, SQL injection on RDS, unencrypted PHI in transit and at rest.
- **Availability Gaps:** Lack of high availability and auto-scaling exposes operations to downtime.
- **Compliance Concerns:** Encryption gaps and incomplete logging threaten HIPAA compliance.
- **Operational Risks:** Resource and connection exhaustion could disrupt care during peak demand.

If left unaddressed, these risks could cause:
- **Direct harm to patients** due to care delays or data unavailability.
- **Severe regulatory penalties** under HIPAA and national data protection laws.
- **Loss of trust** from patients, insurers, and public health partners.

### 9.2 Risk-to-Care Linkage

Healthcare IT risks are not abstract; they directly impact clinical care delivery:

- **Data Breach:** A single PHI leak can erode patient confidence in the hospital.
- **Downtime:** Even one hour without OpenMRS can halt admissions, prescriptions, and emergency care.
- **Ransomware:** An infection can cripple hospital systems, leaving patients untreated or misdiagnosed.

Thus, securing OpenMRS is not just a compliance requirement — it is a **patient safety imperative**.

### 9.3 Strategic Value of Recommendations

The roadmap proposed in Section 8 ensures:

- **Immediate Safeguards:** Encryption, access control, and SQL injection mitigation protect PHI against imminent threats.
- **Resilience:** High availability and auto-scaling reduce downtime risks.
- **Preparedness:** Incident response and monitoring strengthen the hospital's ability to detect, respond, and recover from attacks.
- **Culture of Security:** Training and governance embed risk awareness across technical and clinical staff.

By implementing these measures, AlfredMerie Hospital can confidently demonstrate compliance, resilience, and patient trustworthiness.

### 9.4 Governance & Ongoing Risk Management

Risk management is not a one-time exercise but a continuous cycle. To remain secure and compliant, AlfredMerie should:

1. Adopt NIST CSF as the core governance framework.
2. Review and update the risk register quarterly.
3. Conduct annual HIPAA and ISO/IEC 27001 internal audits.
4. Invest in staff training as cyber risks evolve.
5. Engage leadership in IT governance, ensuring board-level oversight of EMR risks.

### 9.5 Final Message

AlfredMerie Hospital is at a pivotal moment. With EMR at the heart of patient care, cybersecurity is patient safety. By acting decisively on this assessment, the hospital not only reduces risk but also strengthens its strategic reputation as a secure, reliable, and modern healthcare provider.

**The path forward is clear: build resilience, compliance, and trust into every layer of OpenMRS.**

---

## 10. Appendices

### Appendix A: Architecture and Scope Diagram

**Figure 1: OpenMRS Deployment Architecture on AWS Cloud**

```
                          Users (www.alfredmeria.com)
                                    │
                          Amazon Route 53 (DNS)
                                    │
                        AWS WAF (Web Application Firewall)   AWS Shield (DDoS Protection)
                                    │
   ┌────────────────────────────── VPC ───────────────────────────────┐
   │        Availability Zone 1              Availability Zone 2       │
   │   ┌────────────────────┐          ┌────────────────────┐         │
   │   │  Public Subnet      │          │  Public Subnet      │        │
   │   │  NAT Gateway         │          │  NAT Gateway         │        │
   │   ├────────────────────┤          ├────────────────────┤         │
   │   │  App Subnet          │◄─Auto──►│  App Subnet          │        │
   │   │  EC2 (Web App Tier)  │  Scaling │  (Standby)           │        │
   │   ├────────────────────┤          ├────────────────────┤         │
   │   │  DB Subnet           │◄────────►│  DB Subnet           │        │
   │   │  Amazon RDS (Primary)│          │  Amazon RDS (Secondary)│      │
   │   └────────────────────┘          └────────────────────┘         │
   └────────────────────────────────────────────────────────────────┘
                                    │
                          Amazon S3 (Backup and Snapshot Storage)
```

> Full architecture diagram with AWS iconography is available in the original PDF report (`IT_Risk_Assessment_on_OpenMRS_at_AlfredMerie_Hospital.pdf`).

### Appendix B: Risk Matrices and Heat Maps

**Figure 2 & 4: Risk Matrix / Heat Map — OpenMRS EC2 Instance Server**

| Likelihood ↓ / Impact → | 1 (Unlikely) | 2 | 3 (Moderate) | 4 | 5 (Critical) |
|---|---|---|---|---|---|
| **5 (Almost Certain)** | Low | Low | High | High | Critical |
| **4 (Likely)** | Low | Moderate | High | High | **Critical → OEC201, OEC204** |
| **3 (Possible)** | Low | Moderate | High | **High → OEC205** | **High → OEC202, OEC203** |
| **2** | Low | Low | Moderate | Moderate | High |
| **1 (Rare)** | Low | Low | Low | Low | Moderate |

**Key placements:** Critical (Red): OEC201, OEC204 · High (Orange): OEC202, OEC203, OEC205

**Figure 3 & 5: Risk Matrix / Heat Map — OpenMRS RDS Database Server**

| Likelihood ↓ / Impact → | 1 (Unlikely) | 2 | 3 (Moderate) | 4 | 5 (Critical) |
|---|---|---|---|---|---|
| **5 (Almost Certain)** | Low | Low | High | High | **Critical → RDS301, RDS304** |
| **4 (Likely)** | Low | Moderate | **High → RDS305** | High | **Critical → RDS301, RDS304** |
| **3 (Possible)** | Low | Moderate | **High → RDS305** | High | **High → RDS302** |
| **2** | Low | Low | Moderate | Moderate | **High → RDS303** |
| **1 (Rare)** | Low | Low | Low | Low | Moderate |

**Key placements:** Critical: RDS301, RDS304 · High: RDS302, RDS303, RDS305

**Legend:** 🟩 Low · 🟨 Moderate · 🟧 High · 🟥 Critical

> Rendered heat map visuals are available in the original PDF report.

---

<div align="center">

*This document is confidential and intended for internal use by AlfredMerie Hospital only.*

</div>
