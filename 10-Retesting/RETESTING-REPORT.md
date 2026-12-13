# Code0 QA Assessment — Retesting and Regression Report
**Company:** Frigga Cloud Labs
**Position:** Software Test Engineer Intern
**Product Under Test:** Code0 (CodeZero) VS Code Extension v2.3.2
**Prepared by:** VikashiniSri
**Date:** 12 December 2026

---

## SECTION 1 — RETESTING STATEMENT

Retesting was not performed because no Code0 update was released during the assessment period.

The **"New Code update available"** notification appeared at the bottom of VS Code during testing (visible in EV-041 screenshot, bottom status bar). However, it was deliberately not installed during test execution to preserve environment consistency. Installing a mid-session update could change the behaviour of tests already in progress and invalidate earlier results.

Retesting will be performed upon the next available Code0 release using the steps in Section 3.

---

## SECTION 2 — RETESTING STATUS TABLE

| Bug ID | Bug Title | Severity | Original Status | Fix Available | Retest Date | Retest Steps | Retest Result | Final Status |
|--------|-----------|----------|----------------|---------------|-------------|--------------|---------------|--------------|
| BR-001 | `CodeZero: Paste an OpenRouter Key` command missing from Command Palette in v2.3.2 | Medium/P3 | Confirmed | ❌ Not yet | Pending — awaiting Code0 update | Repeat TC-004: Ctrl+Shift+P → type `CodeZero: Paste an OpenRouter Key` | Not yet retested | Open |
| BR-002 | Repository overview incorrectly identifies framework as "Express/Fastify" and reports README missing | Medium/P3 | Confirmed — intermittent | ❌ Not yet | Partially retested via TC-028 | TC-028 rerun in new session: same question `What does this repository do?` | TC-028 did NOT reproduce the error — response was accurate. Confirms intermittent nature. | Open — monitoring |
| BR-003 | `lib/finalhandler.js` listed as internal source module — file does not exist in repository | Medium/P3 | Confirmed | ❌ Not yet | Pending — awaiting Code0 update | Repeat TC-010: `What are the most important modules in this codebase?` | Not yet retested | Open |

---

## SECTION 3 — HOW TO RETEST WHEN AN UPDATE IS AVAILABLE

**Step 1 — Check for update**
1. Open VS Code
2. Press `Ctrl+Shift+P`
3. Type: `CodeZero: Check for Updates`
4. If an update is available, install it
5. Restart VS Code
6. Record the new version number

**Step 2 — Retest BR-001**
1. Press `Ctrl+Shift+P`
2. Type: `CodeZero: Paste an OpenRouter Key`
3. Expected: command appears in palette
4. Record result — Pass if command exists, Fail if still absent

**Step 3 — Retest BR-002**
1. Open Code0 chat with express repository indexed
2. Type: `What does this repository do?`
3. Read response carefully
4. Expected: no mention of Fastify, README correctly found
5. Run at least 3 times to assess whether error recurs
6. Record all 3 results

**Step 4 — Retest BR-003**
1. Open Code0 chat with express repository indexed
2. Type: `What are the most important modules in this codebase? List them and explain what each one does.`
3. Read response — check if `lib/finalhandler.js` appears in the module list
4. Expected: only real lib/ files listed (application.js, express.js, request.js, response.js, utils.js, view.js)
5. Record result

**Step 5 — Regression tests**
After any fix, run these related test cases to confirm nothing else broke:

| Bug Fixed | Regression TCs to Run |
|-----------|----------------------|
| BR-001 | TC-004 (OpenRouter connection) |
| BR-002 | TC-006 (repo purpose), TC-007 (folder structure), TC-010 (key modules) |
| BR-003 | TC-010 (key modules), TC-029 (function name accuracy), TC-030 (dependency name accuracy) |

---

## SECTION 4 — TC-028 PARTIAL RETEST DETAIL

TC-028 served as a partial consistency retest for BR-002 during the same assessment session.

| Item | Detail |
|------|--------|
| Original failure | TC-006 — Code0 stated "Framework: Express/Fastify" and "No README found" |
| Retest method | TC-028 — same question asked in a fresh chat session |
| Retest date | 12 December 2026 (same session) |
| Retest prompt | `What does this repository do?` |
| Retest result | Response correctly identified Express.js 5.3.0 only. Correctly found Readme.md. No Fastify mention. |
| Conclusion | The TC-006 errors are **intermittent AI variability**, not a systematic defect. BR-002 remains open because the error occurred in a real documented test execution and may recur. |
| Evidence | EV-033a, EV-033b |

---

## SECTION 5 — REGRESSION TESTING NOTE

No regression testing was performed during this assessment because:
1. No bug fixes were released during the assessment period
2. Regression testing is only meaningful after a confirmed fix has been applied
3. All 36 original test cases serve as the baseline regression suite

When a Code0 update is released, the full 36-case test suite should be re-executed against the new version to detect any regressions introduced by the update.

---

*Document prepared by: VikashiniSri | Date: 12 December 2026*
