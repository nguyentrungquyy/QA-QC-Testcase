# PeopleHays – E2E Manual Test Cases & QA Roadmap
> **System:** Recruitment Platform Website (October CMS 3 / Laravel / Frontend Theme v3)  
> **Tester:** Nguyen Ngoc Trung Quy (Software Tester / QC)  
> **Scope:** 7 End-to-End User Flows, 69 Detailed Manual Test Cases (P1–P3) mapped to 19 Unit Test Suites (597 Unit Tests, 100% Pass)

---

## 📊 1. Test Suite Summary

- **Total Manual Test Cases:** 69 Test Cases (E2E-A01 to E2E-G06)
- **Unit Test Reference:** 597 Automated Tests (19 Suites in `plugins/pcms/*/tests/*Test.php`)
- **Key Modules Tested:**
  1. **Job Browsing & Search** (E2E-A01 → A09)
  2. **Authentication Flow (Email & Phone OTP)** (E2E-B01 → B16)
  3. **Job Application Flow & CV Upload** (E2E-C01 → C09)
  4. **Candidate Profile & AI CV Autofill** (E2E-D01 → D12)
  5. **Employer Dashboard & Candidate Management** (E2E-E01 → E11)
  6. **Service Packages & Order Lifecycle** (E2E-F01 → F06)
  7. **Non-Functional Testing** (Responsive, Cross-browser, i18n, IDOR Security, Performance) (E2E-G01 → G06)

---

## 📋 2. E2E Manual Test Cases Matrix

| Code | Flow | Scenario | Precondition | Priority | Related Unit Test | Expected Result |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **E2E-A01** | 1. Job Browsing | Homepage displays fully | Guest | P2 | — | Header, banner, job list, footer rendered cleanly without console errors |
| **E2E-A02** | 1. Job Browsing | Keyword + Location filter | ≥ 3 active jobs | P1 | — | Displays matched jobs by keyword/location, pagination works, no duplicates |
| **E2E-A04** | 1. Job Browsing | View active job details | Active job | P1 | `EmployerJobDashboardTest` | Full details, salary, perks, "Apply Now" button visible |
| **E2E-A05** | 1. Job Browsing | Guest opens stopped job | Job stopped | P1 | `EmployerJobDashboardTest` | Guest cannot view content (friendly 404 / error message) |
| **E2E-A06** | 1. Job Browsing | Guest opens expired job | Job expired | P1 | `EmployerJobDashboardTest` | Content hidden from guest view |
| **E2E-B01** | 2. Auth Flow | Click Apply Now while guest | Guest | P1 | `ApplyStartStepTest` | Modal opens on current page without redirection |
| **E2E-B02** | 2. Auth Flow | Invalid email format | Any | P2 | `EmailAuthFlowTest` | Inline validation error, request blocked |
| **E2E-B03** | 2. Auth Flow | Uppercase + trailing spaces | Existing account | P2 | `EmailAuthFlowTest` | Normalized to lowercase trim; recognizes existing user |
| **E2E-B04** | 2. Auth Flow | New email $\rightarrow$ Register form | Unregistered email | P1 | `EmailAuthFlowTest` | Full registration fields presented; required field checks |
| **E2E-B06** | 2. Auth Flow | Valid 6-digit OTP email | Form submitted | P1 | `EmailAuthFlowTest` | Authenticates successfully and proceeds directly to apply modal |
| **E2E-B07** | 2. Auth Flow | Lockout after 5 wrong OTPs | OTP sent | P1 | `EmailAuthFlowTest` | Locked on 5th attempt; subsequent attempts blocked |
| **E2E-B08** | 2. Auth Flow | Resend OTP rate limit | OTP sent | P2 | `EmailAuthFlowTest` | Button disabled until 60s countdown expires |
| **E2E-B10** | 2. Auth Flow | Phone number normalization | Account with phone | P1 | `PhoneAuthFlowTest` | Supports `090...`, `+84...`, `84...`, dashes and spaces |
| **E2E-B12** | 2. Auth Flow | Expired SMS OTP | OTP sent (>2 mins) | P2 | `PhoneAuthFlowTest` | Expired code rejected; resend option displayed |
| **E2E-B13** | 2. Auth Flow | 5 SMS / hour cap | 5 SMS sent in 1 hr | P3 | `PhoneAuthFlowTest` | 6th attempt rejected with hourly rate limit message |
| **E2E-C01** | 3. Job Apply | Apply with unverified contact | Unverified user | P1 | `JobApplyEligibilityTest` | Prompts for phone/email verification first |
| **E2E-C03** | 3. Job Apply | No existing CV | User has no CV | P1 | `ApplyStartStepTest` | CV file upload is mandatory |
| **E2E-C04** | 3. Job Apply | File format & size limits (5MB) | Apply modal | P1 | `ApplyStartStepTest` | PDF, DOCX $\le$ 5MB accepted; $>5$MB, .exe, extensionless rejected |
| **E2E-C06** | 3. Job Apply | Successful application | Eligible user | P1 | `EmployerMailerTest` | Success notification; email with CV sent to employer & admin |
| **E2E-C07** | 3. Job Apply | Re-apply to edit application | Applied job | P1 | `ApplyStartStepTest` | Opens in edit mode, preserves previous cover letter & CV |
| **E2E-C08** | 3. Job Apply | Employer applies to own job | Job owner | P2 | `ApplyStartStepTest` | Blocked with clear permission error |
| **E2E-D02** | 4. CV Autofill | Parse CV from PDF | Real PDF CV | P1 | `CvAiParserTest` | Name, headline, work history & education extracted accurately |
| **E2E-D04** | 4. CV Autofill | Unsupported file format | .doc, .txt | P2 | `CvTextExtractorTest` | Rejected with clear format guidelines |
| **E2E-D08** | 4. CV Autofill | Merge parsed data into profile | Existing profile | P1 | `CvProfileMergerTest` | Appends without overwriting existing data, dates in m/Y |
| **E2E-D09** | 4. CV Autofill | Catalog normalization | CV with `CP ABC`, C++ | P2 | `CvCatalogMatcherTest` | Fuzzy matching ignores suffixes; preserves C++, C# |
| **E2E-E03** | 5. Employer | Upload Business License (GPKD) | Unverified company | P1 | `CompanyVerifyStatusTest` | Uploads successfully, status becomes "Pending Approval" |
| **E2E-E04** | 5. Employer | Post job with 0 vs 1 credit | Credit check | P1 | `JobPostCreditsAndSalaryTest` | 0 credit blocked; 1 credit allowed and decrements to 0 |
| **E2E-E08** | 5. Employer | Job status lifecycle & days left | Employer dashboard | P1 | `EmployerJobDashboardTest` | Accurate remaining days; expired jobs properly marked |
| **E2E-E10** | 5. Employer | Update candidate status | Candidate list | P1 | `EmployerApplicantProfileTest` | New $\rightarrow$ Viewed $\rightarrow$ Offered $\rightarrow$ Hired / Rejected; persists across reload |
| **E2E-E11** | 5. Employer | Role-based candidate access | Company A & B | P1 | `EmployerApplicantProfileTest` | Unauthorized company cannot view another company's candidates |
| **E2E-F02** | 6. Packages | Register service package | Package catalog | P1 | `PackageOrderStatusTest` | Creates order with "Pending" status, notification sent |
| **E2E-F03** | 6. Packages | Activate approved package | Approved order | P1 | `PackageOrderStatusTest` | Status becomes "Active", duration set to +30 days, credits granted |
| **E2E-G01** | 7. Non-Functional | Responsive design | 375px, 768px, 1280px | P2 | — | No horizontal overflow, touch targets accessible |
| **E2E-G04** | 7. Non-Functional | IDOR security check | 2 user accounts | P1 | — | URL parameter tampering (changing applicant ID / CV slug) blocked |

*(See full CSV matrix with all 69 test cases in [`PeopleHays-E2E-Manual-Test-Cases.csv`](./PeopleHays-E2E-Manual-Test-Cases.csv))*

---

## 🗓️ 3. 8-Week QA Practical Roadmap

```mermaid
flowchart LR
    W1["Week 1: System & Architecture"] --> W2["Week 2: Guest & Auth Flows"]
    W2 --> W3["Week 3: Apply & CV Autofill"]
    W3 --> W4["Week 4: Employer & RBAC"]
    W4 --> W5["Week 5: Packages & State Transitions"]
    W5 --> W6["Week 6: Non-Functional & Security"]
    W6 --> W7["Week 7: Regression & Automation"]
    W7 --> W8["Week 8: Summary Report & Demo"]
```

---

## 🐞 4. Standard Bug Report Template

```markdown
### [Bug ID] Summary Title
- **Test Case:** E2E-B08
- **Environment:** Chrome 130 / Windows 11 / Localhost
- **Severity:** Minor | **Priority:** P3
- **Steps to Reproduce:**
  1. Open any active job posting.
  2. Click "Apply Now" > enter new email > submit registration form.
  3. Immediately click "Resend Code" before timer runs down.
- **Actual Result:** Resend button remains active and triggers a duplicate OTP email.
- **Expected Result:** Resend button must be disabled / countdown timer active (60 seconds) before re-requesting OTP.
- **Evidence:** video.mp4, Chrome DevTools Network log.
- **Status:** New
```
