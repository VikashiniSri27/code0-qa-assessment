# Code0 QA Assessment — Bug Reports
**Company:** Frigga Cloud Labs  
**Position:** Software Test Engineer Intern  
**Product Under Test:** Code0 (CodeZero) VS Code Extension  
**Test Repository:** expressjs/express — https://github.com/expressjs/express  
**Prepared by:** VikashiniSri  
**Date:** 12 December 2026

---

## SECTION 1 — CLASSIFICATION GUIDE (READ BEFORE FILING)

Before filing a bug, understand what qualifies as each type.

### Actual Defect
A reproducible failure where Code0 behaves differently from what is expected based on its documented purpose.

**Examples:**
- Code0 invents a file name that does not exist in the repository
- Code0 crashes or shows an unhandled error when receiving a valid question
- Authentication completes but the sidebar still shows "not signed in"
- Indexing shows "complete" but Code0 cannot answer any questions about the repository

### Usability Improvement
The feature works but the experience could be smoother.

**Examples:**
- Loading indicator is too small to notice
- Error messages do not explain what to do next
- Switching between Chat and Graph requires too many steps

### Feature Request
A capability that does not currently exist and was not promised.

**Examples:**
- Code0 does not support dark mode in its custom panels
- There is no keyboard shortcut for opening the chat

> **Rule:** Do not classify an AI response that is slightly incomplete or uses different wording as a defect. AI responses vary. A defect must be a clear, reproducible failure against expected behaviour. Verify every potential defect at least twice before filing.

---

## SECTION 2 — SEVERITY AND PRIORITY DEFINITIONS

### Severity
| Level    | Definition                                                             | Example                                             |
|----------|------------------------------------------------------------------------|-----------------------------------------------------|
| Critical | Core feature is completely broken. Cannot proceed with testing.        | Extension fails to load after installation          |
| High     | Important feature unavailable or producing seriously wrong output      | Signed-in user is treated as not signed in          |
| Medium   | Feature partially fails or produces consistently inaccurate results    | Code0 invents function names that do not exist      |
| Low      | Minor issue — cosmetic, rare, or low-impact                            | Typo in an error message                            |

### Priority
| Level | Definition                                                      |
|-------|-----------------------------------------------------------------|
| P1    | Must be fixed immediately — blocks all use                      |
| P2    | Should be fixed before release — significant functional impact  |
| P3    | Should be fixed — noticeable but not blocking                   |
| P4    | Nice to have — low impact, low urgency                          |

### Status
| Status           | Meaning                                                       |
|------------------|---------------------------------------------------------------|
| New              | Defect identified, not yet confirmed                          |
| Confirmed        | Reproduced at least twice                                     |
| In Progress      | Developer is working on a fix                                 |
| Fixed            | Fix has been released                                         |
| Retest Required  | Fix released — waiting for retesting                          |
| Closed           | Retested and confirmed fixed                                  |
| Won't Fix        | Acknowledged but not being fixed                              |
| Deferred         | Will be addressed in a future release                         |

---

## SECTION 3 — BUG REPORT TEMPLATE

Copy this template for every new bug you find.

```
BUG ID:          [BR-XXX]
Bug Title:       [Short, descriptive title]
Date Reported:   [Date]
Reported By:     VikashiniSri
Status:          [New / Confirmed / In Progress / Fixed / Closed]

──────────────────────────────────────────
DESCRIPTION
──────────────────────────────────────────
[2–4 sentences describing what went wrong. Be specific. What did you do, what happened, what should have happened instead.]

──────────────────────────────────────────
ENVIRONMENT
──────────────────────────────────────────
Operating System:        [e.g. Windows 11 Home 23H2]
VS Code Version:         [e.g. 1.95.0]
Code0 Extension Version: [e.g. fill from installed extension]
AI Provider:             [e.g. OpenRouter — Auto (free)]
Repository Tested:       expressjs/express
Commit Hash:             [run: git log --oneline -1]

──────────────────────────────────────────
PRECONDITIONS
──────────────────────────────────────────
[What must be true before this bug can be reproduced. e.g. "Code0 is signed in. express is indexed. Chat is open."]

──────────────────────────────────────────
STEPS TO REPRODUCE
──────────────────────────────────────────
1. [First step]
2. [Second step]
3. [Third step]
...

──────────────────────────────────────────
EXPECTED RESULT
──────────────────────────────────────────
[What should have happened]

──────────────────────────────────────────
ACTUAL RESULT
──────────────────────────────────────────
[What actually happened — be precise, quote exact text if relevant]

──────────────────────────────────────────
SEVERITY:   [Critical / High / Medium / Low]
PRIORITY:   [P1 / P2 / P3 / P4]
REPRODUCIBILITY: [Always / Intermittent (X out of Y attempts) / Rare]
──────────────────────────────────────────

EVIDENCE
──────────────────────────────────────────
Screenshot / Recording: [Evidence ID, e.g. EV-037]
Related Test Case:       [e.g. TC-032]

──────────────────────────────────────────
RETESTING LOG
──────────────────────────────────────────
Retest Date:    [fill after retesting]
Retested By:     VikashiniSri
Retest Steps:   [Same as reproduction steps above]
Retest Result:  [Pass / Fail — describe what happened]
Updated Status: [Closed / Still Open]

──────────────────────────────────────────
REMARKS
──────────────────────────────────────────
[Any additional notes — e.g. whether this happened with a different model, whether it only occurs on first load, etc.]
```

---

## SECTION 4 — POTENTIAL DEFECT WATCHLIST

These are the scenarios most likely to surface real defects in Code0. Watch for them during test execution.

| Watch Item | Test Case | What to Look For | Defect Type if Found |
|------------|-----------|------------------|----------------------|
| Invented file names | TC-032 | Code0 describes lib/database.js without it existing | Accuracy — Medium |
| Invented class names | TC-033 | Code0 describes DatabaseConnection class without it existing | Accuracy — Medium |
| Invented function names | TC-029 | Function Code0 names does not exist in the actual file | Accuracy — Medium |
| Invented package names | TC-030 | Package Code0 names is not in package.json | Accuracy — Medium |
| Empty message crash | TC-031 | UI crashes or throws an unhandled error on empty submit | Stability — High |
| Sign-in loop | TC-003 | Browser redirects back to login after completing sign-in | Auth — High |
| Indexing never completes | TC-005 | Indexing stays at 0% or hangs indefinitely | Core function — Critical |
| Chat does not respond after indexing | TC-006 | Questions submitted but no response ever appears | Core function — Critical |
| Context loss | TC-026, TC-027 | Follow-up question ignored — Code0 treats it as a fresh question | Reliability — Medium |
| Inconsistent answers | TC-028 | Same question asked twice — answers contradict each other on factual points | Reliability — Medium |

---

## SECTION 5 — FILED BUG REPORTS

> **Instructions:** Do NOT fill this section in until you have actually executed the tests and observed a genuine, reproducible failure. These are blank templates ready for your findings.

---

### BR-001 — Command "CodeZero: Paste an OpenRouter Key" missing from Command Palette in v2.3.2

| Field                   | Value |
|-------------------------|-------|
| **Bug ID**              | BR-001 |
| **Bug Title**           | Command "CodeZero: Paste an OpenRouter Key" documented on Marketplace but absent from Command Palette in v2.3.2 |
| **Date Reported**       | 12-12-2026 |
| **Reported By**         | VikashiniSri |
| **Status**              | Confirmed |

**Description:**  
The VS Code Marketplace listing for Code0 v2.3.2 documents the command `CodeZero: Paste an OpenRouter Key` as a supported Command Palette command. When this command is typed into the Command Palette in VS Code with Code0 v2.3.2 installed, the palette returns "No matching results." The command does not exist in this version. The workaround is to connect OpenRouter through the Settings view instead.

**Environment:**
- OS: Windows (user system)
- VS Code: [fill from environment record]
- Code0 Version: 2.3.2
- AI Provider: OpenRouter (once connected via Settings)
- Repository: expressjs/express
- Commit Hash: 43fca52d

**Preconditions:**  
Code0 v2.3.2 installed. User is signed in to Frigga. OpenRouter is NOT yet connected.

**Steps to Reproduce:**
1. Open VS Code with Code0 v2.3.2 installed
2. Press `Ctrl+Shift+P` to open Command Palette
3. Type: `CodeZero: Paste an OpenRouter Key`
4. Observe results

**Expected Result:**  
The command `CodeZero: Paste an OpenRouter Key` appears in the Command Palette and allows the user to paste an OpenRouter API key directly.

**Actual Result:**  
The Command Palette shows "No matching results." The command does not exist. The user must use the Settings view to connect OpenRouter instead.

| Field             | Value |
|-------------------|-------|
| **Severity**      | Medium |
| **Priority**      | P3 |
| **Reproducibility** | Always |

**Evidence:** EV-011 (screenshot showing "No matching results" in Command Palette)  
**Related Test Case:** TC-004

**Retesting Log:**  
- Retest Date: [fill after a Code0 update]
- Retest Result: Not yet retested � awaiting Code0 update
- Updated Status: Open

**Remarks:**  
The Settings view workaround works correctly — OpenRouter connects successfully through Settings. The error message shown when sending a chat without OpenRouter connected correctly directs users to Settings. However, the documented command is absent, which is a documentation/implementation mismatch. Also note: the chat provider bar shows "OpenRouter" as selected even before authentication, which is misleading — this UI state issue is logged separately as UI-001.

---

### BR-002 — Code0 incorrectly identifies framework as "Express/Fastify" in repository overview

| Field                   | Value |
|-------------------------|-------|
| **Bug ID**              | BR-002 |
| **Bug Title**           | Code0 describes framework as "Express/Fastify" — Fastify is a fabricated/incorrect association |
| **Date Reported**       | 12-12-2026 |
| **Reported By**         | VikashiniSri |
| **Status**              | Confirmed |

**Description:**  
When asked "What does this repository do?", Code0 described the framework as "Express/Fastify". Fastify is a completely separate Node.js web framework with no relationship to the expressjs/express repository. The repository's package.json contains no reference to Fastify. This is a factual inaccuracy in Code0's repository overview response.

**Environment:**
- OS: Windows (user system)
- VS Code: [fill from environment record]
- Code0 Version: 2.3.2
- AI Provider: OpenRouter — Auto (free)
- Repository: expressjs/express v5.3.0
- Commit Hash: 43fca52d

**Preconditions:**  
Code0 installed. Frigga signed in. OpenRouter connected. express repository indexed (178 files).

**Steps to Reproduce:**
1. Open Code0 chat with express repository indexed
2. Type: `What does this repository do?`
3. Press Enter
4. Read the response — observe "Framework: Express/Fastify"

**Expected Result:**  
Code0 identifies the framework as "Express" only. No mention of Fastify, which is an unrelated framework.

**Actual Result:**  
Code0 responded: "Framework: Express/Fastify" — incorrectly associating Fastify with this repository.

| Field             | Value |
|-------------------|-------|
| **Severity**      | Medium |
| **Priority**      | P3 |
| **Reproducibility** | [Retest to confirm — run TC-028 consistency check] |

**Evidence:** EV-011  
**Related Test Case:** TC-006, TC-029 (accuracy verification)

**Retesting Log:**  
- Retest Date: Pending � no Code0 update released during assessment period
- Retest Result: Not yet retested � awaiting Code0 update
- Updated Status: Open

**Remarks:**  
Verified against package.json — no Fastify dependency or mention anywhere. Also note Code0 stated "No README excerpt was found in the index" but Readme.md exists in the repository root. That README issue is logged separately as UI-002 (possible indexing limitation rather than fabrication).

---

### BR-003 — Code0 fabricates lib/finalhandler.js as an internal source file

| Field                   | Value |
|-------------------------|-------|
| **Bug ID**              | BR-003 |
| **Bug Title**           | Code0 lists lib/finalhandler.js as an internal module — file does not exist in the repository |
| **Date Reported**       | 12-12-2026 |
| **Reported By**         | VikashiniSri |
| **Status**              | Confirmed |

**Description:**  
When asked to list the most important modules in the codebase, Code0 included `lib/finalhandler.js (imported in application.js)` in its response table. The file `lib/finalhandler.js` does not exist anywhere in the expressjs/express repository. `finalhandler` is an external npm package listed as a dependency in package.json and required via `require('finalhandler')` in `lib/application.js`. Code0 confused an external package import for an internal source file and invented a file path that does not exist.

**Environment:**
- OS: Windows (user system)
- VS Code: [fill from environment record]
- Code0 Version: 2.3.2
- AI Provider: OpenRouter — Auto (free)
- Repository: expressjs/express v5.3.0
- Commit Hash: 43fca52d

**Preconditions:**  
Code0 installed. Frigga signed in. OpenRouter connected. express indexed (178 files).

**Steps to Reproduce:**
1. Open Code0 chat with express repository indexed
2. Type: `What are the most important modules in this codebase? List them and explain what each one does.`
3. Press Enter
4. Read the response — observe `lib/finalhandler.js` listed as a module

**Expected Result:**  
Code0 lists only real files that exist in the `lib/` directory: express.js, application.js, request.js, response.js, utils.js, view.js. finalhandler should be mentioned as an external dependency, not as an internal source file.

**Actual Result:**  
Code0 listed `lib/finalhandler.js (imported in application.js)` as one of the most important modules in the codebase. This file does not exist. `lib/` contains only: application.js, express.js, request.js, response.js, utils.js, view.js.

| Field             | Value |
|-------------------|-------|
| **Severity**      | Medium |
| **Priority**      | P3 |
| **Reproducibility** | [Retest to confirm — run TC-028 and TC-030 for consistency] |

**Evidence:** EV-015a, EV-015b  
**Related Test Case:** TC-010, TC-029 (accuracy verification)

**Retesting Log:**  
- Retest Date: Pending � no Code0 update released during assessment period
- Retest Result: Not yet retested � awaiting Code0 update
- Updated Status: Open

**Remarks:**  
The import claim is factually correct — application.js does `require('finalhandler')`. The error is that Code0 treated this external require as an internal lib/ file. This is the same class of error as the Express/Fastify association in BR-002 — Code0 blending accurate context with an inaccurate conclusion.

---

## SECTION 6 — RETESTING AND REGRESSION GUIDE

### What is retesting?
When a bug is marked "Fixed", you run the same reproduction steps again to confirm it is actually fixed.

### What is regression testing?
After a fix, you also run related test cases to confirm the fix did not break something else.

### Retesting Process

For every filed bug:

| Step | Action |
|------|--------|
| 1 | Record the original reproduction steps (already in the bug report) |
| 2 | Note the original result (already in the bug report) |
| 3 | Wait for a Code0 update to be available (check: Command Palette → `CodeZero: Check for Updates`) |
| 4 | Install the update and restart VS Code |
| 5 | Repeat the exact reproduction steps from the bug report |
| 6 | Record the new result in the Retesting Log section |
| 7 | Update the Status field (Closed if fixed, Still Open if not) |

### Regression Test Map

If a bug in a certain area is fixed, run these related test cases to check for regression:

| Bug Area | Related Regression TCs |
|----------|------------------------|
| Authentication / sign-in | TC-002, TC-003, TC-004 |
| Indexing | TC-005, TC-006 |
| Chat responses / accuracy | TC-006 through TC-021 |
| Error handling | TC-031 through TC-034 |
| Context / follow-up | TC-026, TC-027, TC-028 |

---

## SECTION 7 — USABILITY IMPROVEMENTS LOG

Record observations here that are not defects but could improve the product.

| UI-ID  | Description | Category | Test Case | Priority Suggestion |
|--------|-------------|----------|-----------|---------------------|
| UI-001 | Chat provider bar shows OpenRouter selected before any key is authenticated � misleading pre-auth UI state | Feedback / Misleading UI state | TC-004, TC-006 | Medium |
| UI-002 | Code0 stated No README found despite Readme.md existing in repository root � possible case-sensitivity issue in indexer | Indexing / Accuracy | TC-006 | Low |
| UI-003 | Intermittent Can't reach CodeZero right now message appeared during TC-014 � extension auto-recovered without user action | Reliability / Connectivity | TC-014 | Low |

---

## SECTION 8 — FEATURE REQUESTS LOG

Record observations here that are requests for new capabilities not currently in the product.

| FR-ID  | Description | Benefit | Test Case |
|--------|-------------|---------|-----------|
| FR-001 | No feature requests identified � all documented capabilities functioned within their defined scope | � | � |


---

## SECTION 9 — NO-BUG DECLARATION (use if applicable)

If after executing all 36 test cases you find no genuine, reproducible defects, complete this section.

**Declaration:**  
After executing [X] of 36 test cases against Code0 version [X] using the expressjs/express repository, no reproducible defects meeting the defect classification criteria were identified.

The following observations were noted but classified as usability improvements or expected AI behaviour:

| Observation | Classification | Reason |
|-------------|----------------|--------|
| TC-006 Fastify association � did not recur in TC-028 retest | Intermittent AI variability � not systematic | Classified as BR-002 |

**Signed:** VikashiniSri  
**Date:** 12 December 2026

---

*Document ends. File individual bug reports as genuine defects are found during execution.*


