# Data Retention, Deletion & Archival Policy

**Author:** Swastee Regmi

**Date:** 1/1/2027

**Applicability:** NIST, SOC 2, ISO/IEC 27001, GDPR/CCPA

---

## 1. Overview

**Purpose:** Define how long different categories of data are stored, where they live, and how they are permanently destroyed when they are no longer needed.

**Why it matters:** Reduces breach radius because data you have already deleted cannot be leaked, satisfies storage limitation and "Right to Erasure" mandates under global privacy laws (see 'gdpr-vs-ccpa-technical-mapping.md').

**Scope:** Applies to all production databases, storage spaces, application logos, caches, and backups.

---

## 2. Data Classification & Retention Matrix

Teams must tag all new data stores with one of the following categories. When multiple rules apply, the longest mandatory legal retention period wins. 

| Data Category | Examples | Retention Period | Deletion Method | Primary Driver |
| **Ephemeral/Operational** |
| **Customer Account Data** |
| **Security & Audit Logs** |
| **Financial & Billing Records** |
| **Anonymous Analysis**|

