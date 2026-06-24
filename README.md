# Gmail Compose Function – Test Cases

This repository contains manual test cases written for the **Gmail Compose** feature, covering the specific flow of composing and sending an email with:

- **Subject:** `Incubyte`
- **Body:** `QA test for Incubyte`

---

## 📁 File Structure

```
├── Gmail_Compose_Test_Cases.xlsx   # All test cases (Traditional + BDD)
└── README.md
```

---

## 📋 What's Covered

The test cases are split across two sheets inside the Excel file.

### Sheet 1 – Traditional Test Cases
Written in a standard QA format with the following columns:

| Column | Description |
|---|---|
| TC ID | Unique test case identifier |
| Test Scenario | High-level area being tested |
| Test Case Description | What specifically is being verified |
| Pre-conditions | What needs to be true before the test runs |
| Steps to Execute | Step-by-step actions |
| Test Data | Inputs used |
| Expected Result | What should happen |
| Actual Result | To be filled during test execution |
| Status | Pass / Fail |
| Test Type | Positive / Negative |

### Sheet 2 – BDD Test Cases
Written in **Gherkin format** (Given / When / Then), the way you'd typically write them for tools like Cucumber or SpecFlow.

| Column | Description |
|---|---|
| TC ID | Unique identifier |
| Feature | Feature being tested |
| Scenario | One-line scenario name |
| Given | Pre-condition / context |
| When | The action performed |
| Then | Expected outcome |
| And / But | Additional assertions or exceptions |
| Type | Positive / Negative |

---

## 🧪 Test Summary

| Type | Traditional | BDD | Total |
|---|---|---|---|
| Positive | 15 | 10 | 25 |
| Negative | 10 | 10 | 20 |
| **Total** | **25** | **20** | **45** |

---

## ✅ Scenarios Covered

**Positive flows**
- Opening the compose window (button + keyboard shortcut `C`)
- Filling in Subject: `Incubyte`
- Filling in Body: `QA test for Incubyte`
- Sending to a valid recipient
- Verifying the email lands in Sent folder
- Auto-saving to Drafts on close
- CC and BCC fields
- Adding a valid attachment
- Minimise / restore and full-screen compose
- Multiple compose windows open simultaneously
- Bold formatting via toolbar

**Negative flows**
- Sending without a recipient
- Invalid email format in To field
- Sending with empty subject (warning prompt)
- Sending with empty body (warning prompt)
- Discarding a draft (verifying it's NOT saved)
- Attaching a file over 25 MB
- Attaching a blocked file type (`.exe`)
- Sending while offline / no network
- XSS script injection in subject field
- Sending to a non-existent email domain (bounce-back)

---

## 🛠 Environment

- **Application:** Gmail (Web)
- **Browser:** Google Chrome (latest)
- **Test Type:** Manual
- **Date:** June 2026

---

## 📝 Notes

- The "Actual Result" and "Status" columns in the Excel sheet are left blank intentionally — these are to be filled in during actual test execution.
- Negative test cases highlighted in **red/peach** rows; positive ones in **green** rows for quick visual scanning.
- BDD scenarios are written in first-person Gherkin style and can be directly used as feature file templates for automation (Cucumber / Playwright / Cypress).
