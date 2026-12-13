# Code0 QA Assessment — Master README
**Company:** Frigga Cloud Labs | **Position:** Software Test Engineer Intern
**Product:** Code0 (CodeZero) VS Code Extension
**Prepared by:** VikashiniSri | **Date:** 12 December 2026
**Code0 Version:** 2.3.2 | **Repository Tested:** expressjs/express v5.3.0
**Assessment Result:** 36 test cases executed — 34 Pass, 2 Fail — 94.4% pass rate

---

## WHAT IS IN THIS FOLDER

This folder contains all deliverables for the Code0 QA assessment, executed on 12 December 2026.

```
Code0-QA-Assessment/
│
├── README.md                             ← This file — start here
│
├── 01-Environment-Setup/
│   └── ENVIRONMENT-SETUP-GUIDE.md       ← Environment record + setup steps
│
├── 02-Repository-Selection/
│   └── REPOSITORY-SELECTION-REPORT.md  ← 3 candidates evaluated — expressjs/express selected
│
├── 03-Test-Cases/
│   └── TEST-CASES-MASTER.md             ← 36 test cases with actual results
│
├── 04-Coverage-Matrix/
│   └── COVERAGE-MATRIX.md               ← 100% execution rate, 94.4% pass rate
│
├── 05-Bug-Reports/
│   └── BUG-REPORTS.md                   ← 3 confirmed bugs (BR-001, BR-002, BR-003)
│
├── 06-Usage-Reflection/
│   └── USAGE-REFLECTION.md              ← 5 real Code0 usage examples with verification
│
├── 07-Final-Report/
│   └── QA-ASSESSMENT-REPORT.md          ← Complete 17-section professional QA report
│
├── 08-CSV-Sheets/
│   ├── TEST-CASES.csv                   ← 36 test cases with actual results (Excel)
│   ├── BUG-REPORTS.csv                  ← 3 bug reports (Excel)
│   ├── COVERAGE-MATRIX.csv              ← Coverage data (Excel)
│   └── USABILITY-AND-FEATURE-LOG.csv   ← 4 usability findings (Excel)
│
├── 09-Evidence-Screenshots/
│   ├── EVIDENCE-INDEX.md                ← Full list of all 63 evidence items with descriptions
│   └── Code0_Evidence_Screenshots.docx ← All 63 screenshots embedded (download to view)
│
└── 10-Retesting/
    └── RETESTING-REPORT.md              ← Retesting status for all 3 confirmed bugs
```

---

## EVIDENCE SCREENSHOTS

All 63 screenshots are stored in `09-Evidence-Screenshots/Code0_Evidence_Screenshots.docx`.

> **To view screenshots:** GitHub cannot preview Word documents. Click `Code0_Evidence_Screenshots.docx` on GitHub then click **Download**. Open in Microsoft Word or Google Docs to view all 63 labelled screenshots.

The `EVIDENCE-INDEX.md` file in the same folder lists every evidence item with its ID, description, and linked test case.

---

## ASSESSMENT SUMMARY

| Metric | Value |
|--------|-------|
| Total test cases | 36 |
| Executed | 36 (100%) |
| Passed | 34 |
| Failed | 2 |
| Pass rate | 94.4% |
| Confirmed bugs | 3 (all Medium/P3) |
| Usability improvements | 4 |

### Failed Tests
| TC | Reason | Bug |
|----|--------|-----|
| TC-006 | Code0 described framework as "Express/Fastify" (Fastify is unrelated) | BR-002 |
| TC-010 | Code0 listed lib/finalhandler.js as internal source file (does not exist) | BR-003 |

### Confirmed Bugs
| ID | Title | Severity | Note |
|----|-------|----------|------|
| BR-001 | `CodeZero: Paste an OpenRouter Key` command missing from Command Palette in v2.3.2 | Medium/P3 | TC-004 is PASS because OpenRouter was connected successfully via Settings. BR-001 is a separate finding — the documented Command Palette shortcut does not exist. Connection worked; documented command did not. |
| BR-002 | Repository overview incorrectly identifies framework as "Express/Fastify" | Medium/P3 | Intermittent — did not recur in TC-028 consistency retest. Classified as intermittent AI variability. Not fixed — still open and monitored. |
| BR-003 | lib/finalhandler.js listed as internal module — file does not exist | Medium/P3 | Confirmed — lib/ contains only 6 files. finalhandler is an external npm package. |

---

## ENVIRONMENT

| Item | Value |
|------|-------|
| OS | Windows 11 x64 Build 10.0.26300 |
| VS Code | 1.146.0 |
| Code0 | 2.3.2 |
| Node.js | 24.22.1 |
| Git | 2.47.0.windows.1 |
| AI Provider | OpenRouter — Auto (free) |
| Repository | expressjs/express v5.3.0 — commit 43fca52d |

---

## DELIVERABLES CHECKLIST

| Deliverable | File | Status |
|-------------|------|--------|
| Environment and setup report | 01-Environment-Setup/ENVIRONMENT-SETUP-GUIDE.md | ✅ Complete |
| Repository selection with justification | 02-Repository-Selection/REPOSITORY-SELECTION-REPORT.md | ✅ Complete |
| 36 test cases with actual results | 03-Test-Cases/TEST-CASES-MASTER.md | ✅ Complete |
| Scenario coverage matrix | 04-Coverage-Matrix/COVERAGE-MATRIX.md | ✅ Complete |
| 3 confirmed bug reports | 05-Bug-Reports/BUG-REPORTS.md | ✅ Complete |
| 5 usage reflection examples | 06-Usage-Reflection/USAGE-REFLECTION.md | ✅ Complete |
| 17-section QA report | 07-Final-Report/QA-ASSESSMENT-REPORT.md | ✅ Complete |
| Excel-compatible test case sheet | 08-CSV-Sheets/TEST-CASES.csv | ✅ Complete |
| Excel-compatible bug report sheet | 08-CSV-Sheets/BUG-REPORTS.csv | ✅ Complete |
| Screenshot evidence | 09-Evidence-Screenshots/Code0_Evidence_Screenshots.docx (download to view — 63 screenshots) | ✅ Complete |
| Retesting report | 10-Retesting/RETESTING-REPORT.md | ✅ Complete |


---

## WHAT IS IN THIS FOLDER

This folder contains all deliverables for the Code0 QA assessment.

```
Code0-QA-Assessment/
│
├── README.md                          ← This file — start here
│
├── 01-Environment-Setup/
│   └── ENVIRONMENT-SETUP-GUIDE.md    ← Step-by-step setup + environment record table
│
├── 02-Repository-Selection/
│   └── REPOSITORY-SELECTION-REPORT.md ← Evaluation of 3 candidates + recommendation
│
├── 03-Test-Cases/
│   └── TEST-CASES-MASTER.md          ← 36 complete test cases with prompts + expected results
│
├── 04-Coverage-Matrix/
│   └── COVERAGE-MATRIX.md            ← Scenario coverage matrix + calculation guide
│
├── 05-Bug-Reports/
│   └── BUG-REPORTS.md                ← Bug report templates + classification guide + retesting log
│
├── 06-Usage-Reflection/
│   └── USAGE-REFLECTION.md           ← 5 usage reflection templates + interview prep
│
├── 07-Final-Report/
│   └── QA-ASSESSMENT-REPORT.md       ← Full professional QA report (all sections)
│
├── 08-CSV-Sheets/
│   ├── TEST-CASES.csv                ← All 36 test cases in Excel-compatible format
│   ├── BUG-REPORTS.csv               ← Bug report sheet in Excel-compatible format
│   ├── COVERAGE-MATRIX.csv           ← Coverage matrix in Excel-compatible format
│   └── USABILITY-AND-FEATURE-LOG.csv ← Usability improvements + feature requests log
│
└── 09-Evidence-Screenshots/
    └── [place all screenshots here]  ← Named EV-001.png, EV-002.png, etc.
```

---

## HOW TO WORK THROUGH THIS ASSESSMENT

Work in this exact order:

### STEP 1 — Set up the environment
Open `01-Environment-Setup/ENVIRONMENT-SETUP-GUIDE.md`  
Follow every step. Take every screenshot marked 📸.  
Fill in the environment record table.

### STEP 2 — Clone the test repository
```powershell
cd C:\Users\vikashini\Downloads
git clone https://github.com/expressjs/express.git
```
Open the cloned folder in VS Code.  
Add it to Code0's index.  
Wait for indexing to complete.

### STEP 3 — Execute test cases
Open `03-Test-Cases/TEST-CASES-MASTER.md`  
Work through TC-001 to TC-036 in order.  
For each test case:
- Enter the exact prompt into Code0
- Read and record the actual result
- Take a screenshot (note the Evidence ID)
- Mark the status: Pass / Fail / Blocked
- Verify against the source code as instructed

### STEP 4 — Fill in the coverage matrix
Open `04-Coverage-Matrix/COVERAGE-MATRIX.md`  
Count your Pass / Fail / Blocked totals per category.  
Calculate coverage and pass rate percentages.

### STEP 5 — File bug reports
If you found genuine, reproducible defects:  
Open `05-Bug-Reports/BUG-REPORTS.md`  
Fill in BR-001, BR-002, BR-003 for each confirmed defect.  
Follow the classification guide strictly.

### STEP 6 — Write usage reflections
Open `06-Usage-Reflection/USAGE-REFLECTION.md`  
Fill in EX-001 to EX-005 based on real interactions.  
These must reflect actual Code0 responses — do not guess.

### STEP 7 — Complete the final report
The final report is complete. Open `07-Final-Report/QA-ASSESSMENT-REPORT.md` to review all 17 sections.

### STEP 8 — Update the CSV sheets
Open each file in `08-CSV-Sheets/`  
Transfer your actual results, bug reports, and coverage data.  
These are ready to open directly in Microsoft Excel or Google Sheets.

### STEP 9 — Organise evidence
Place all screenshots in `09-Evidence-Screenshots/`  
Name them: `EV-001-description.png`, `EV-002-description.png`, etc.

---

## QUICK REFERENCE — TEST PROMPTS

These are all the prompts to submit to Code0 during testing. Enter them exactly as written.

| TC | Prompt |
|----|--------|
| TC-006 | `What does this repository do?` |
| TC-007 | `What are the main folders in this project and what is each one for?` |
| TC-008 | `What is the entry point of this application?` |
| TC-009 | `Describe the architecture of this project. How are the main components organised?` |
| TC-010 | `What are the most important modules in this codebase? List them and explain what each one does.` |
| TC-011 | `What does the file lib/express.js do?` |
| TC-012 | `Explain the file lib/application.js. What is it responsible for?` |
| TC-013 | `What does the Router class in lib/router/index.js do? How does it work?` |
| TC-014 | `Explain the Layer class in lib/router/layer.js. What is its role in routing?` |
| TC-015 | `What does lib/request.js do? What does it add to Node's default HTTP request?` |
| TC-016 | `What is the purpose of lib/utils.js? What functions does it contain?` |
| TC-017 | `How does lib/express.js connect to lib/application.js? Trace the relationship between these two files.` |
| TC-018 | `How does lib/router/index.js use lib/router/layer.js? What is the relationship between these two files?` |
| TC-019 | `Which file is responsible for query string parsing and how is it connected to the rest of the application?` |
| TC-020 | `Which files in this project import lib/utils.js? List all of them.` |
| TC-021 | `How does an incoming HTTP request flow through this codebase? Trace the path from the entry point to where a route handler is called.` |
| TC-022 | `What are the main dependencies of this project? List them and explain what each one does.` |
| TC-023 | `What is path-to-regexp used for in this project? Which file uses it and why?` |
| TC-024 | `What does the finalhandler dependency do in this project?` |
| TC-025 | `Explain the package.json file. What does the main field point to, and what are the most important scripts?` |
| TC-026 | `You mentioned the entry point. What exactly does it export? List every export.` |
| TC-027 | `Going back to what you said about the Router — what exactly happens when next() is called inside a middleware?` |
| TC-028 | `What does this repository do?` (in a NEW chat session) |
| TC-031 | (empty message — do not type anything) |
| TC-032 | `What does the file lib/database.js do?` |
| TC-033 | `Explain the DatabaseConnection class in this project.` |
| TC-034 | `asdkjhaskdjhaksdhasd` |

---

## DELIVERABLES CHECKLIST

Use this before submitting your assessment.

| Deliverable | File | Status |
|-------------|------|--------|
| Environment and setup report | 01-Environment-Setup/ENVIRONMENT-SETUP-GUIDE.md | [ ] |
| Selected repository with justification | 02-Repository-Selection/REPOSITORY-SELECTION-REPORT.md | [ ] |
| 30+ test cases with actual results | 03-Test-Cases/TEST-CASES-MASTER.md | [ ] |
| Scenario coverage matrix | 04-Coverage-Matrix/COVERAGE-MATRIX.md | [ ] |
| Bug reports | 05-Bug-Reports/BUG-REPORTS.md | [ ] |
| Retesting and regression results | 05-Bug-Reports/BUG-REPORTS.md (retesting sections) | [ ] |
| Code0 usage reflection (5 examples) | 06-Usage-Reflection/USAGE-REFLECTION.md | [ ] |
| Professional QA report | 07-Final-Report/QA-ASSESSMENT-REPORT.md | [ ] |
| Excel-compatible test case sheet | 08-CSV-Sheets/TEST-CASES.csv | [ ] |
| Excel-compatible bug report sheet | 08-CSV-Sheets/BUG-REPORTS.csv | [ ] |
| Screenshot evidence | 09-Evidence-Screenshots/ | [ ] |

---

*All templates are prepared. Fill in actual results during and after test execution.*
