# Code0 QA Assessment — Scenario Coverage Matrix
**Company:** Frigga Cloud Labs  
**Position:** Software Test Engineer Intern  
**Product Under Test:** Code0 (CodeZero) VS Code Extension  
**Test Repository:** expressjs/express  
**Prepared by:** VikashiniSri  
**Date:** 12 December 2026

---

## INSTRUCTIONS

Fill in the Pass / Fail / Blocked counts after executing all test cases.  
Calculate coverage percentage using this formula:

```
Coverage % = (Pass + Fail) / Total Cases × 100
```

Blocked cases are excluded from coverage percentage because they were not executed.

A "Fail" result still counts toward coverage — it means the test ran and produced a result.  
Only "Blocked" cases reduce coverage.

---

## COVERAGE MATRIX TABLE

| # | Category | Scenarios Tested | TC IDs | Total Cases | Pass | Fail | Blocked | Coverage % |
|---|----------|-----------------|--------|-------------|------|------|---------|------------|
| 1 | A. Installation and Configuration | Extension install, Activation, Frigga sign-in, OpenRouter connection, Repository indexing | TC-001 to TC-005 | 5 | 5 | 0 | 0 | 100% |
| 2 | B. Repository Understanding | Project purpose, Folder structure, Entry point, Architecture, Key modules | TC-006 to TC-010 | 5 | 3 | 2 | 0 | 100% |
| 3 | C. File Investigation | lib/express.js, application.js, router/index.js, router/layer.js, request.js, utils.js | TC-011 to TC-016 | 6 | 6 | 0 | 0 | 100% |
| 4 | D. Cross-File Investigation | express→application link, router→layer link, query middleware wiring, utils importers, request flow trace | TC-017 to TC-021 | 5 | 5 | 0 | 0 | 100% |
| 5 | E. Dependency Investigation | All dependencies listed, path-to-regexp usage, finalhandler usage, package.json structure | TC-022 to TC-025 | 4 | 4 | 0 | 0 | 100% |
| 6 | F. Follow-up and Context | Follow-up on entry point, Clarification on router/next(), Consistency check | TC-026 to TC-028 | 3 | 3 | 0 | 0 | 100% |
| 7 | G. Accuracy and Reliability | Function name verification, Dependency name verification | TC-029 to TC-030 | 2 | 2 | 0 | 0 | 100% |
| 8 | H. Error Handling | Empty input, Non-existent file, Non-existent class, Nonsensical input | TC-031 to TC-034 | 4 | 4 | 0 | 0 | 100% |
| 9 | I. Usability | Response formatting, Navigation and loading feedback | TC-035 to TC-036 | 2 | 2 | 0 | 0 | 100% |
| | **TOTALS** | | | **36** | **34** | **2** | **0** | **100%** |

---

## HOW TO CALCULATE YOUR COVERAGE PERCENTAGE (PER CATEGORY)

**Example calculation for Category A (5 cases):**
- If Pass = 4, Fail = 1, Blocked = 0:
- Coverage = (4 + 1) / 5 × 100 = **100%**
- If Pass = 3, Fail = 1, Blocked = 1:
- Coverage = (3 + 1) / (5 - 1) × 100 = 4/4 × 100 = **100%** of executed cases
- Alternatively state: 4 of 5 cases executed (80% execution rate)

---

## OVERALL PASS RATE FORMULA

```
Pass Rate % = Pass Count / (Pass + Fail) × 100
```

This shows the quality of the product — what percentage of executed tests actually passed.

---

## RESULTS SUMMARY (Fill in after execution)

| Metric | Value |
|--------|-------|
| Total test cases | 36 |
| Total executed | 36 |
| Total passed | 34 |
| Total failed | 2 |
| Total blocked | 0 |
| Overall execution rate | 100% |
| Overall pass rate | 94.4% |
| Confirmed bugs found | 3 |
| Usability improvements identified | 4 |
| Feature requests noted | 0 |

---

## RISK AND GAP ANALYSIS

After execution, fill in this section to explain any gaps in coverage.

| Gap / Risk | Reason | Impact |
|------------|--------|--------|
| Network interruption test not performed | Could not safely interrupt network during live testing without risking data loss | Low — edge case, not part of core functionality |
| TC-020 blocked on first attempt | Code0 showed multi-window conflict error on first run | Low — rerun in same session succeeded and passed |
| Screenshots EV-002, EV-007, EV-009, EV-036 not captured | These setup-stage screenshots were missed during execution | Low — later screenshots confirm the same state |
| PDF version of final report | PDF export requires manual tool — not automated | Low — Markdown report is complete and readable |

---

*Document ends. Update after test execution is complete.*
