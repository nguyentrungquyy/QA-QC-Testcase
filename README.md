# Software Quality Assurance (QA/QC) & Testing Portfolio
> **Candidate:** Nguyen Ngoc Trung Quy  
> **Position:** Software Tester / QC (Fresher / Junior)  
> **Contact:** [nguyentrungquyy@gmail.com](mailto:nguyentrungquyy@gmail.com) | 0393597798 | District 7, Ho Chi Minh City  
> **GitHub:** [https://github.com/nguyentrungquyy](https://github.com/nguyentrungquyy)

---

## 📌 Executive Summary

Welcome to my **Software Testing / Quality Control (QA/QC) Portfolio**. 

This repository documents the testing artifacts, checklists, test case designs, defect lifecycle reports, and system user guides produced across my real-world testing projects:

1. **SureHCS – Enterprise HR Management System** *(Lac Viet Computing Corporation)*: Web Portal & Android Mobile Application.
2. **PeopleHays – Recruitment Platform Website** *(People Heist)*: October CMS 3 / Laravel / Frontend Theme v3.

---

## 🎯 Key Metrics & Highlights

| Metric | Details |
| :--- | :--- |
| **Test Cases Authored & Executed** | **450+ Test Cases** (SureHCS) & **69 E2E Test Cases** (PeopleHays) |
| **Defects Detected & Tracked** | **60+ Bugs** logged with root-cause HTTP status codes, SQL cross-checks, and steps to reproduce |
| **Automated Unit Test Mapping** | Referred to **597 automated tests (100% pass rate)** across 19 test suites to scope manual testing |
| **Testing Techniques Applied** | Equivalence Partitioning, Boundary Value Analysis (BVA), Decision Table, State Transition Testing |
| **Investigation & Tools** | Chrome DevTools (Console, Network HTTP 4xx/5xx errors), SQL (SELECT, WHERE, JOIN), JSON dynamic schemas, Postman, Excel |
| **Platforms Tested** | Web Portal (Responsive) & Mobile App (Android OS) |

---

## 🗂️ Repository Structure

```text
QA-QC-Testcase/
├── 01-Test-Checklists/              # Comprehensive test checklists by modules & releases
│   ├── Checklist-Long-Thanh-Mobile.xlsx
│   ├── Checklist-Tuyen-Dung-TAKA.xlsx
│   ├── Checklist-VSA-Mobile.xlsx
│   └── Checklist-Phat-Trien-SDX-ABI.xlsx
├── 02-Test-Cases/                   # Test case designs, execution logs & E2E matrices
│   ├── PeopleHays-E2E-Manual-Test-Cases.md     # 69 E2E test cases across 7 flows + 8-week QA roadmap
│   ├── PeopleHays-E2E-Manual-Test-Cases.csv    # Raw CSV data with 597 unit test mapping
│   ├── TC-Days2.xlsx
│   ├── Test-Cases-Detail.docx
│   ├── Test-Execution-Recruitment.xlsx
│   ├── Test-Execution-24-09.docx
│   └── Test-Scenarios.docx
├── 03-Bug-Reports/                  # Defect reports with steps to reproduce, actual vs expected, and evidence
│   ├── Bug-Report-Recruitment.docx
│   ├── Bug-Report-LongThanh-Portal.docx
│   ├── Bug-Report-Mobile.docx
│   ├── Bug-Report-Mobile-LongThanh.docx
│   ├── Bug-Report-VSA-Mobile.docx
│   ├── Bug-Report-21-10.docx
│   └── Bug-Report-30-09.docx
├── 04-Documentation-UserGuides/     # End-user training documentation & system schemas
│   ├── HDSD-Quy-Trinh-Tuyen-Dung.docx
│   ├── HDSD-Quy-Trinh-Tuyen-Dung-Cho-Nha-Tuyen-Dung.docx
│   └── Schema-Quyet-Dinh.json
└── 05-Sample-Test-Data/             # Sanitized test data for CV upload and resume parsing verification
    └── CV-Upload-Testing/
```

---

## 🚀 Projects Overview

### Project 1: SureHCS – HR Management System
* **Company:** Lac Viet Computing Corporation
* **Platform:** Web Portal & Android Mobile App
* **Key Modules:** Recruitment & Onboarding, Multi-level Approval Workflows (Leave, Overtime, Business Trip, Late/Early), GPS Attendance, Mobile Payslip, Role-based Access Control (RBAC).
* **Key Tasks:**
  - Designed and executed 450+ test cases across functional, regression, and UAT cycles.
  - Logged and tracked 60+ defects using Chrome DevTools (Console/Network HTTP 4xx/5xx) and SQL queries.
  - Authored standard testing checklists and the official user guide for the Recruitment module.

### Project 2: PeopleHays – Recruitment Website
* **Company:** People Heist
* **Platform:** Web (October CMS 3 / Laravel / Frontend Theme v3)
* **Scope:** 7 core flows: Job browsing, OTP authentication (email/phone), job application with CV upload, AI CV Autofill, employer job dashboard & candidate CRM, service package lifecycle, non-functional testing.
* **Key Tasks:**
  - Designed 69 manual test cases (P1–P3 priority) mapped to 19 unit test suites (597 tests).
  - Applied boundary value analysis (file size 5MB, OTP attempt lockout after 5 fails, resend timers).
  - Tested state transition lifecycle for employer service package orders (Pending $\rightarrow$ Approved $\rightarrow$ Active $\rightarrow$ Expired).

---

## 🔒 Confidentiality & Sanitization Notice
All test artifacts in this repository have been strictly reviewed and sanitized:
- No internal company passwords, secret tokens, or private accounts are stored.
- All candidate test data consists exclusively of dummy profiles created for file upload and parsing testing.

---

## 📬 Contact & Connect
- **Full Name:** Nguyen Ngoc Trung Quy
- **Email:** [nguyentrungquyy@gmail.com](mailto:nguyentrungquyy@gmail.com)
- **Phone:** 0393 597 798
- **Location:** District 7, Ho Chi Minh City, Vietnam
