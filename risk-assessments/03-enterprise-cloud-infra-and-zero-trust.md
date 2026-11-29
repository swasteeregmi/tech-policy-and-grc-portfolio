# Enterprise Cloud Infrastructure and Zero-Trust Identity Risk Assessment Framework

**Document Control:** Version 1.0 | **Author:** Swastee Regmi | **Date:** 11/28/2026

**Evaluation Scope:** Multi-cloud production environments (AWS, Azure), SaaS administrative planes, and enterprise Identity Provider (IdP) configurations.

**Target Standards:** NIST CSF 2.0, NIST SP 800-207 (Zero Trust Architecture), ISO/IEC 27001:2022, Cloud Security Alliance (CSA)

---

## 1. Executive Summary and Purpose
This framework establishes baseline risk evaluation criteria and access governance controls for enterprise cloud workloads and identity infrastructure. As organizations transition away from perimeter-based network security, misconfigured cloud storage, over-privileged service accounts, and fragmented identity federation represent primary vectors for data exfiltration. All cloud architectures and privileged identity workflows must be assessed against this framework prior to production deployment and during annual compliance audits.

---

## 2. Risk Profiling Model
Cloud workloads and identity integrations are classified into three tiers based on data sensitivity, privilege scope, and network exposure:

|**Risk Tier**|**Profile Characteristics**|**Operational Mandate**|
|:---|:---|:---|
|**Tier 1: Critical/High Risk**| Public-facing cloud workloads, production databases storing regulated data (PII, PHI, PCI), or root/global administrator accounts | Mandatory Zero-Trust enforcement: phishing-resistant MFA, Privileged Access Management (PAM), and automated Cloud Security Posture Management (CSPM) blocking |
|**Tier 2: Managed/Moderate Risk**| Internal-only cloud applications, staging environments with masked datasets, or Single Sign-On (SSO) integrations for standard business SaaS tools | Permitted pending Infrastructure-as-Code (IaC) security scanning, role-based access control (RBAC) least-privilege validation, and centralized Security Information and Event Management (SIEM) log ingestion |
|**Tier 3: Low Risk**| Isolated sandbox environments, developer testing containers with synthetic data, and read-only internal documentation portals | Approved under baseline automated guardrails, mandatory resource tagging, and 30-day automatic credential rotation |

---

## 3. Core Control Domains & Assessment Criteria

* **Identity & Privilege Boundaries (NIST SP 800-207):** Elimination of standing admin privileges, enforcement of conditional access policies, and lifecycle governance for non-human identities (API keys, Auth tokens).
  
* **Configuration & Drift Management (Cloud Security Alliance (CSA) Cloud Control Matrix (CCM)):** Mandatory pre-deployment checks and continuous detection of configuration drift.
  
* **Network Micro-Segmentation (NIST CSF PR.IR-01):** Prohibit direct public internet exposure for databases, object storage, and management interfaces; mandate private endpoints or identity-aware proxies (a security access layer that sits in front of applications and verifies user identity and policy rules before allowing requests through).
  
* **Telemetry & Auditability (ISO/IEC 27001):** Keep identity audit logs to a centralized, write-once-read-many (WORM) SIEM repository. Retain searchable logs for 90 days and cold archival logs for a minimum of 365 days to support forensic and regulatory investigations.

--- 

## 4. Risk Scoring Methodology & Assessment Workflow

Before receiving production authorization, system owners must complete a structured assessment:

**1. Architecture Intake & Tier Classification:** The engineering team submits an architectural data-flow diagram and data-classification manifest. GRC assigns an initial Risk Tier based on Section 2 criteria. 

**2. Inherent Risk Scoring:** GRC calculates inherent risk using a 5x5 matrix evaluating Exploitability (network exposure, identity complexity) against Business Impact (data sensitivity, availability criticality). Scores of 15-25 trigger a mandatory Cloud Security Architecture review.

**3. Control Verification & Gap Analysis:** Technical assessors validate automated evidence against Section 3 controls.

**4. Residual Risk Sign-Off:** Once the required controls are verified, GRC calculates residual risk. Systems with Low or Moderate residual risk receive an Authority to Operate (ATO); High residual risk requires formal remediation or an executive exception prior to launch.

---

## 5. Exception Management & Remediation Service Level Agreement (SLAs)

|**Finding Severity**|**Residual Risk Score**|**Remediation SLA**|**Escalation & Exception Authority**|
|:---|:---|:---|:---|
|**Critical**|**20-25**| 7 Calendar Days (or immediate deployment block) | CISO & VP of Engineering (Max 30-day waiver with compensating controls) |
|**High**|**15-19**| 30 Calendar Days | Director of Information Security & System Owner (Max 90-day waiver) |
|**Moderate**|**8-14**| 90 Calendar Days | GRC Lead & Engineering Manager (Max 180-day waiver) |
|**Low**|**1-7**| 180 Calendar Days (Next scheduled maintenance) | Tracked in backlog; no formal executive waiver required |

---

## 6. Governance Roles & Regulatory Crosswalk (a structured mapping table)

|**Governance Activity**|**Cloud/Platform Engineering**|**Security Operations (SecOps)**|**Tech GRC & Compliance**|**Executive Leadership (CISO)**|
|:---|:---|:---|:---|:---|
|**Architecture Intake & IaC Tagging**| R/A | C | I | I |
|**Tier Classification & Control Assessment**| C | C | R/A | I |
|**Cloud Security Posture Management (CSPM) & SIEM Alert**| R/A | C | I | I |
|**Tier 1 Risk Exception Approval**| C | C | R | A |

_(R = Responsible, A = Accountable, C = Consulted, I = Informed)_
