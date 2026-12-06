# 🔐 NetworkWalks – Week 4: Black-Box Penetration Testing

**Cybersecurity & Ethical Hacking Internship | Batch B084**


**Client:** Mediroza General Hospital

**Project Type:** Black-Box Penetration Testing & Vulnerability Assessment

**Duration:** 5 Days

**Engagement Type:** Authorized Training Exercise

---

## 📌 Project Overview

This project focuses on performing a black-box penetration testing assessment of a web application from an external attacker's perspective, without access to its internal source code.

The objective was to understand how security weaknesses, exposed resources, authentication issues, document encryption, and database backup exposure can affect an organization's security.

The project was divided into four milestones, covering reconnaissance, PDF encryption analysis, information exposure investigation, and professional penetration testing report preparation.

> **Disclaimer:** This repository documents an authorized educational training exercise. All testing must remain within the explicitly authorized scope. No real patient information, credentials, or confidential client records are included in this repository.

---

## 🎯 Project Objectives

- Understand black-box penetration testing methodology.
- Perform website reconnaissance and technology fingerprinting.
- Examine authentication and access-control mechanisms.
- Analyse password-protected PDF documents.
- Investigate PDF metadata and encryption configurations.
- Understand the security implications of exposed database backups.
- Identify potential information disclosure risks.
- Prepare a structured penetration testing report with remediation recommendations.

---

## 🗂️ Project Milestones

### M1 – Initial Access & Reconnaissance

**Objective:** Understand the target web application's external attack surface and investigate potential security weaknesses.

**Activities:**

- Performed website reconnaissance.
- Examined publicly accessible resources.
- Analysed website responses and technology information.
- Studied authentication and access-control security concepts.
- Documented observations and supporting evidence.

**Tools Used:**

- WHOIS
- WhatWeb
- cURL
- Nmap
- Kali Linux

**Key Learning:** Understanding the external attack surface and identifying potential entry points during a black-box assessment.

---

### M2 – PDF Encryption Analysis

**Objective:** Investigate the encryption configurations of three password-protected PDF documents.

**Activities:**

- Examined three PDF files using Kali Linux.
- Identified PDF versions and encryption configurations.
- Analysed encryption properties using ExifTool.
- Examined PDF security information using QPDF.
- Investigated document properties using PDFInfo.
- Explored password-auditing concepts and PDF verification.

**Tools Used:**

- QPDF
- ExifTool
- PDFInfo
- Kali Linux

**Technical Observations:**

| Property                  | Observed Result |
| ------------------------- | --------------- |
| PDF Version               | 1.4             |
| Encryption                | Standard V2.3   |
| Encryption Strength       | 128-bit         |
| Security Handler Revision | R = 3           |
| Documents Analysed        | 3               |

**Key Learning:** Understanding PDF encryption mechanisms, document security properties, and the importance of strong password protection.

---

### M3 – Database & Information Exposure Analysis

**Objective:** Investigate document metadata and understand the security implications of exposed database backup files.

**Activities:**

- Examined PDF metadata and document properties.
- Investigated references to legacy resources in the training materials.
- Analysed the structure of a MySQL database backup.
- Examined the database schema and table relationships.
- Studied staff salary and shareholder data structures in the supplied training dataset.
- Evaluated the potential impact of confidential database exposure.

**Database Components Analysed:**

| Table          | Description                                       |
| -------------- | ------------------------------------------------- |
| `staff`        | Employee information and salary records           |
| `shareholders` | Shareholder information and ownership percentages |

**Key Learning:** Understanding how exposed database backups can reveal sensitive organizational information and create significant confidentiality risks.

---

### M4 – Professional Penetration Testing Report

**Objective:** Consolidate the assessment activities into a structured professional report.

**Report Structure:**

1. Executive Summary
2. Scope and Methodology
3. Findings and Evidence
4. Risk Rating
5. Recommendations and Remediation

**Key Learning:** A penetration test is not complete until technical observations are documented, their impact is assessed, and actionable remediation recommendations are provided.

---

## 🛠️ Tools & Technologies

| Tool       | Purpose                                                |
| ---------- | ------------------------------------------------------ |
| Kali Linux | Penetration testing environment                        |
| WHOIS      | Domain registration reconnaissance                     |
| WhatWeb    | Website technology fingerprinting                      |
| cURL       | HTTP request and response analysis                     |
| Nmap       | Network and service assessment within authorized scope |
| QPDF       | PDF encryption analysis                                |
| ExifTool   | Metadata inspection                                    |
| PDFInfo    | PDF document property analysis                         |
| MySQL      | Database backup and schema analysis                    |

---

## 📚 Key Learnings

Through this project, I strengthened my understanding of:

- Black-box penetration testing methodology.
- Website reconnaissance and attack surface analysis.
- Authentication and access-control concepts.
- PDF encryption and document security.
- Metadata analysis and information disclosure.
- MySQL database backup structures.
- Confidential data protection.
- Vulnerability documentation and risk assessment.
- Security recommendations and remediation strategies.

---

## 📁 Repository Structure

```text
NetworkWalks-Week4-Pentest/
│
├── README.md
│
├── M1-Initial-Access/
│   ├── reconnaissance.md
│   └── findings.md
│
├── M2-PDF-Encryption/
│   ├── encryption-analysis.md
│   └── observations.md
│
├── M3-Database-Exposure/
│   ├── database-analysis.md
│   └── findings.md
│
├── M4-Pentest-Report/
│   └── penetration-testing-report.pdf
│
└── Evidence/
    ├── M1/
    ├── M2/
    ├── M3/
    └── M4/
```

---

## 🔒 Security & Responsible Disclosure

This project is intended strictly for authorized educational purposes.

- Testing must remain within the approved scope.
- No unauthorized access to external systems is permitted.
- No real patient records or employee personal information should be published.
- Passwords, private credentials, and confidential database backups must not be committed.
- Screenshots and evidence must be sanitized before publication.
- Security findings should be reported through appropriate responsible disclosure channels.

---

## 🙏 Acknowledgement

I would like to express my gratitude to **NetworkWalks** and **Waqas Karim (CCIE)** for providing this hands-on cybersecurity learning opportunity, practical guidance, and exposure to real-world penetration testing methodologies.

This experience has helped me strengthen my practical knowledge and continue developing my skills in cybersecurity and ethical hacking.

---

**#NetworkWalks #CyberSecurity #EthicalHacking #PenetrationTesting #KaliLinux #WebApplicationSecurity #VulnerabilityAssessment**
