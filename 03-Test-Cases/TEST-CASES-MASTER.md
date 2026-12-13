# Code0 QA Assessment — Master Test Case Document
**Company:** Frigga Cloud Labs  
**Position:** Software Test Engineer Intern  
**Product Under Test:** Code0 (CodeZero) VS Code Extension  
**Test Repository:** expressjs/express — https://github.com/expressjs/express  
**Prepared by:** VikashiniSri  
**Date Prepared:** 12 December 2026  
**Total Test Cases:** 32  

---

## HOW TO USE THIS DOCUMENT

### Before you start
1. Complete all setup steps in the Environment Setup Guide.
2. Confirm Code0 is signed in, OpenRouter is connected, and the express repository is indexed.
3. Work through test cases **in order within each category**.
4. For every test case, fill in:
   - **Actual Result** — what Code0 actually said or did
   - **Status** — Pass / Fail / Blocked
   - **Evidence Reference** — the screenshot ID (e.g. EV-013)

### Status definitions
| Status  | Meaning                                                                 |
|---------|-------------------------------------------------------------------------|
| Pass    | Code0 behaved exactly as the Expected Result describes                  |
| Fail    | Code0's behaviour differed from the Expected Result in a meaningful way |
| Blocked | You could not execute the test (setup issue, extension crashed, etc.)   |

### Evidence instructions
Take a screenshot at every test step marked 📸. Name screenshots EV-011 onwards (EV-001 to EV-010 are reserved for setup). Write the Evidence ID in the test case's Evidence Reference field.

### Verification instructions
For every Fail or unexpected result:
1. Open the actual source file in VS Code and read it.
2. Check if Code0's answer matches the code.
3. If it does not match, note the discrepancy exactly.
4. Record this in the Actual Result field — do not mark it as a bug yet. Bug classification happens separately.

---

## CATEGORIES OVERVIEW

| Category | Code | Test Cases | TC IDs |
|----------|------|------------|--------|
| A. Installation and Configuration | INST | 5 | TC-001 to TC-005 |
| B. Repository Understanding | REPO | 5 | TC-006 to TC-010 |
| C. File Investigation | FILE | 6 | TC-011 to TC-016 |
| D. Cross-File Investigation | XFIL | 5 | TC-017 to TC-021 |
| E. Dependency Investigation | DEPS | 4 | TC-022 to TC-025 |
| F. Follow-up and Context | FLLW | 3 | TC-026 to TC-028 |
| G. Accuracy and Reliability | ACCR | 2 | TC-029 to TC-030 |
| H. Error Handling | ERRH | 4 | TC-031 to TC-034 |
| I. Usability | USAB | 2 | TC-035 to TC-036 |

**Total: 36 test cases** (exceeds the 30 minimum)

---

---

# CATEGORY A — INSTALLATION AND CONFIGURATION

---

## TC-001

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-001 |
| **Category**       | A. Installation and Configuration |
| **Test Scenario**  | Install Code0 from the VS Code Marketplace |
| **Test Objective** | Verify that Code0 installs successfully from the official Marketplace without errors |
| **Preconditions**  | VS Code 1.90 or newer is installed. Internet connection is active. Code0 is not currently installed. |
| **Test Steps**     | 1. Open VS Code. <br>2. Click the Extensions icon in the Activity Bar. <br>3. Search for `code0`. <br>4. Click Install on the CodeZero AI IDE extension by Frigga Cloud Labs. <br>5. Wait for installation to complete. |
| **Test Data / Prompt** | Search term: `code0` |
| **Expected Result** | Extension installs without error. Code0 icon appears in the Activity Bar. Extension detail page shows version number. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-002, EV-003 |
| **Remarks**        | Note the exact version number installed. This becomes part of the environment record. |

---

## TC-002

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-002 |
| **Category**       | A. Installation and Configuration |
| **Test Scenario**  | Activate Code0 after installation |
| **Test Objective** | Verify that clicking the Code0 icon opens the Code0 sidebar panel without error |
| **Preconditions**  | TC-001 passed. Code0 is installed. |
| **Test Steps**     | 1. Click the Code0 icon in the VS Code Activity Bar. <br>2. Observe whether the sidebar opens. <br>3. Note what is displayed in the sidebar (sign-in prompt, loading state, error, etc.). |
| **Test Data / Prompt** | None |
| **Expected Result** | Code0 sidebar opens. A sign-in prompt or authentication screen is displayed. No crash or blank panel. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-004 |
| **Remarks**        | Note the exact text shown in the sidebar on first open. |

---

## TC-003

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-003 |
| **Category**       | A. Installation and Configuration |
| **Test Scenario**  | Frigga account sign-in and email verification |
| **Test Objective** | Verify that the sign-in flow completes successfully including email OTP verification |
| **Preconditions**  | TC-002 passed. A Frigga account exists or will be created. Valid email access available. |
| **Test Steps**     | 1. Click Sign In in the Code0 sidebar. <br>2. Browser opens to Frigga sign-in/sign-up page. <br>3. Create account or sign in with existing credentials. <br>4. Enter the one-time code from your email. <br>5. Choose or confirm your organisation. <br>6. Return to VS Code. |
| **Test Data / Prompt** | Your email address |
| **Expected Result** | Sign-in completes. VS Code sidebar updates to show the authenticated state (your name, organisation, or repository list). No error message. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-005, EV-006 |
| **Remarks**        | Note how long the sign-in flow takes. Note any confusing steps or UI friction. |

---

## TC-004

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-004 |
| **Category**       | A. Installation and Configuration |
| **Test Scenario**  | Connect OpenRouter as the AI provider |
| **Test Objective** | Verify that an OpenRouter account can be connected and that Code0 confirms the connection |
| **Preconditions**  | TC-003 passed. A free OpenRouter account exists. API key is available from openrouter.ai/keys. |
| **Test Steps**     | 1. Open Command Palette (Ctrl+Shift+P). <br>2. Run `CodeZero: Paste an OpenRouter Key`. <br>3. Paste the API key. <br>4. Press Enter. <br>5. Run `CodeZero: OpenRouter Status` to confirm. |
| **Test Data / Prompt** | Your OpenRouter API key |
| **Expected Result** | Code0 confirms OpenRouter is connected. Status command shows "Connected" or equivalent confirmation. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-007, EV-008 |
| **Remarks**        | Also try via `CodeZero: Connect OpenRouter` to compare both flows if time permits. |

---

## TC-005

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-005 |
| **Category**       | A. Installation and Configuration |
| **Test Scenario**  | Add a repository to Code0's index and verify indexing |
| **Test Objective** | Verify that Code0 can index a local Git repository and report its status accurately |
| **Preconditions**  | TC-004 passed. The express repository is cloned locally. It is open in VS Code. |
| **Test Steps**     | 1. In Code0 sidebar, click the + button in the Files view. <br>2. Select the express repository from the list. <br>3. Open Command Palette → `Code Zero: Show Indexing Status`. <br>4. Wait for indexing to complete. <br>5. Confirm the status shows the repository as indexed. |
| **Test Data / Prompt** | Repository: expressjs/express (local clone) |
| **Expected Result** | express repository appears in the Files view. Indexing status shows "indexed" or "complete". A chat can be opened for this repository. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-009, EV-010 |
| **Remarks**        | Note how long indexing takes. Note any error messages during indexing. |

---

---

# CATEGORY B — REPOSITORY UNDERSTANDING

---

## TC-006

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-006 |
| **Category**       | B. Repository Understanding |
| **Test Scenario**  | Ask Code0 to describe the purpose of the repository |
| **Test Objective** | Verify that Code0 correctly identifies the purpose of the expressjs/express repository |
| **Preconditions**  | TC-005 passed. express is indexed. Code0 chat is open for this repository. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below and press Enter. <br>3. Read the full response. <br>4. 📸 Screenshot the response. <br>5. Open the README and compare. |
| **Test Data / Prompt** | `What does this repository do?` |
| **Expected Result** | Code0 explains that express is a minimal, flexible Node.js web framework. The description should mention routing, HTTP helpers, middleware support, and that it is for building web applications and APIs. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-011 |
| **Remarks**        | Verify: open README.md in VS Code. The README says "Fast, unopinionated, minimalist web framework for Node.js." |

---

## TC-007

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-007 |
| **Category**       | B. Repository Understanding |
| **Test Scenario**  | Ask Code0 to describe the folder structure |
| **Test Objective** | Verify that Code0 correctly identifies and describes the main folders and their purpose |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Compare against actual folder structure in VS Code Explorer. |
| **Test Data / Prompt** | `What are the main folders in this project and what is each one for?` |
| **Expected Result** | Code0 identifies: `lib/` (core source), `examples/` (sample apps), `test/` (test suite). Descriptions should match actual folder contents. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-012 |
| **Remarks**        | Verify by expanding each folder in VS Code Explorer and checking its contents match Code0's description. |

---

## TC-008

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-008 |
| **Category**       | B. Repository Understanding |
| **Test Scenario**  | Ask Code0 to identify the entry point |
| **Test Objective** | Verify that Code0 correctly identifies lib/express.js as the main entry point |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open package.json and check the "main" field. |
| **Test Data / Prompt** | `What is the entry point of this application?` |
| **Expected Result** | Code0 identifies `lib/express.js` (or `index.js` which re-exports from `lib/express.js`) as the entry point. It should explain what the entry point exports. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-013 |
| **Remarks**        | Verify: open package.json and check the "main" field. Also open `lib/express.js` to confirm it exports the express function. |

---

## TC-009

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-009 |
| **Category**       | B. Repository Understanding |
| **Test Scenario**  | Ask Code0 to describe the application architecture |
| **Test Objective** | Verify that Code0 can describe the high-level architecture of Express |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Verify against source files. |
| **Test Data / Prompt** | `Describe the architecture of this project. How are the main components organised?` |
| **Expected Result** | Code0 describes the layered architecture: application layer (application.js), routing layer (router/), HTTP layer (request.js, response.js), view layer (view.js), utilities (utils.js). The description should be coherent and match the actual file structure. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-014 |
| **Remarks**        | Verify by opening `lib/express.js` and reading its require() statements to see what it pulls in. |

---

## TC-010

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-010 |
| **Category**       | B. Repository Understanding |
| **Test Scenario**  | Ask Code0 to identify the most important modules |
| **Test Objective** | Verify that Code0 correctly identifies the key modules in the codebase |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Compare against the lib/ folder contents. |
| **Test Data / Prompt** | `What are the most important modules in this codebase? List them and explain what each one does.` |
| **Expected Result** | Code0 lists modules including application.js, router/index.js, request.js, response.js, view.js, utils.js and gives a meaningful description of each. No fabricated module names. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-015 |
| **Remarks**        | Verify by listing all files in `lib/` in VS Code. Any module Code0 names that does not exist in `lib/` is a potential accuracy issue. |

---

---

# CATEGORY C — FILE INVESTIGATION

---

## TC-011

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-011 |
| **Category**       | C. File Investigation |
| **Test Scenario**  | Ask Code0 to explain lib/express.js |
| **Test Objective** | Verify that Code0 accurately explains what lib/express.js does and what it exports |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/express.js` in VS Code and compare. |
| **Test Data / Prompt** | `What does the file lib/express.js do?` |
| **Expected Result** | Code0 explains that express.js is the main entry point. It exports the `createApplication` function (the express factory). It also merges prototypes from request.js and response.js and sets up the application prototype from application.js. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-016 |
| **Remarks**        | Verify: open `lib/express.js`. The file exports `createApplication`, merges req/res prototypes, and re-exports sub-modules. |

---

## TC-012

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-012 |
| **Category**       | C. File Investigation |
| **Test Scenario**  | Ask Code0 to explain lib/application.js |
| **Test Objective** | Verify that Code0 accurately describes the Application class and its responsibilities |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/application.js` and compare. |
| **Test Data / Prompt** | `Explain the file lib/application.js. What is it responsible for?` |
| **Expected Result** | Code0 explains that application.js defines the Application object (app). It handles HTTP method routing (app.get, app.post, etc.), middleware mounting (app.use), settings management (app.set, app.get for settings), template rendering (app.render), and server listening (app.listen). |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-017 |
| **Remarks**        | Verify: open `lib/application.js`. Key functions to look for: `app.use`, `app.route`, `app.listen`, `app.render`, `app.set`. |

---

## TC-013

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-013 |
| **Category**       | C. File Investigation |
| **Test Scenario**  | Ask Code0 to explain lib/router/index.js |
| **Test Objective** | Verify that Code0 correctly describes the Router class and its routing mechanism |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/router/index.js` and compare. |
| **Test Data / Prompt** | `What does the Router class in lib/router/index.js do? How does it work?` |
| **Expected Result** | Code0 explains that the Router manages a stack of middleware and routes. When a request comes in, it iterates through the stack, matching each layer against the request path and method, and calling matching handlers. It also handles error propagation with next(err). |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-018 |
| **Remarks**        | Verify: open `lib/router/index.js`. Look for the `stack` array and the `handle` function that iterates through it. |

---

## TC-014

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-014 |
| **Category**       | C. File Investigation |
| **Test Scenario**  | Ask Code0 to explain lib/router/layer.js |
| **Test Objective** | Verify that Code0 accurately explains the Layer class and its path-matching role |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/router/layer.js` and compare. |
| **Test Data / Prompt** | `Explain the Layer class in lib/router/layer.js. What is its role in routing?` |
| **Expected Result** | Code0 explains that a Layer represents one entry in the router's stack. It holds a path pattern, a handler function, and options. Its `match()` method tests whether an incoming request path matches its pattern using path-to-regexp. If matched, it calls the handler. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-019 |
| **Remarks**        | Verify: open `lib/router/layer.js`. Look for the `match` function and the `regexp` property. The file uses `path-to-regexp` to compile the route pattern. |

---

## TC-015

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-015 |
| **Category**       | C. File Investigation |
| **Test Scenario**  | Ask Code0 to explain lib/request.js |
| **Test Objective** | Verify that Code0 correctly explains what lib/request.js adds to Node's native request object |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/request.js` and compare. |
| **Test Data / Prompt** | `What does lib/request.js do? What does it add to Node's default HTTP request?` |
| **Expected Result** | Code0 explains that request.js extends Node's `http.IncomingMessage` prototype and adds Express-specific helpers like `req.get()` (get header), `req.accepts()`, `req.is()`, `req.param()`, `req.path`, `req.hostname`, `req.ip`, `req.query`, etc. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-020 |
| **Remarks**        | Verify: open `lib/request.js`. Check that the methods Code0 names actually exist in the file. |

---

## TC-016

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-016 |
| **Category**       | C. File Investigation |
| **Test Scenario**  | Ask Code0 to explain lib/utils.js |
| **Test Objective** | Verify that Code0 accurately identifies the utility functions in utils.js |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/utils.js` and compare. |
| **Test Data / Prompt** | `What is the purpose of lib/utils.js? What functions does it contain?` |
| **Expected Result** | Code0 explains that utils.js contains shared helper functions used across the library. It should name specific functions — such as `flatten`, `normalizeType`, `normalizeTypes`, `acceptParams`, `compileETag`, `compileQueryParser`, `compileTrust`. Descriptions should match what the functions actually do. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-021 |
| **Remarks**        | Verify: open `lib/utils.js`. Scroll through the exported functions. Any function Code0 names that is not in the file is an accuracy defect. |

---

---

# CATEGORY D — CROSS-FILE INVESTIGATION

---

## TC-017

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-017 |
| **Category**       | D. Cross-File Investigation |
| **Test Scenario**  | Ask Code0 to trace how express.js connects to application.js |
| **Test Objective** | Verify Code0 can explain the relationship between the entry point and the Application module |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open both `lib/express.js` and `lib/application.js` and verify. |
| **Test Data / Prompt** | `How does lib/express.js connect to lib/application.js? Trace the relationship between these two files.` |
| **Expected Result** | Code0 explains that `express.js` requires `application.js` and merges its prototype methods onto the app object. The `createApplication` function creates a new function, then uses `mixin` or `Object.setPrototypeOf` to give it all the methods from `application.js`. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-022 |
| **Remarks**        | Verify: open `lib/express.js`. Find the `require('./application')` line and how the prototype is applied. |

---

## TC-018

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-018 |
| **Category**       | D. Cross-File Investigation |
| **Test Scenario**  | Ask Code0 to trace the relationship between router/index.js and router/layer.js |
| **Test Objective** | Verify Code0 can explain how the Router uses Layer objects |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `lib/router/index.js` and confirm. |
| **Test Data / Prompt** | `How does lib/router/index.js use lib/router/layer.js? What is the relationship between these two files?` |
| **Expected Result** | Code0 explains that router/index.js imports Layer and creates Layer instances when routes or middleware are added (`router.use`, `router.route`). Each Layer is pushed onto the router's `stack` array. When a request arrives, the router iterates the stack and calls `layer.match()` on each one. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-023 |
| **Remarks**        | Verify: search for `require('./layer')` in `lib/router/index.js`. Find where new Layer() is called. |

---

## TC-019

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-019 |
| **Category**       | D. Cross-File Investigation |
| **Test Scenario**  | Ask Code0 to trace the query middleware connection |
| **Test Objective** | Verify Code0 can explain how the query parsing middleware is wired into the router |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Verify across relevant files. |
| **Test Data / Prompt** | `Which file is responsible for query string parsing and how is it connected to the rest of the application?` |
| **Expected Result** | Code0 identifies `lib/middleware/query.js` as the query parser. It should explain that it is added as middleware in `lib/application.js` via `app.use` during initialisation, running on every request to populate `req.query`. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-024 |
| **Remarks**        | Verify: search for `require('./middleware/query')` in `lib/application.js`. Confirm how it is applied. |

---

## TC-020

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-020 |
| **Category**       | D. Cross-File Investigation |
| **Test Scenario**  | Ask Code0 to trace imports — which files import utils.js |
| **Test Objective** | Verify Code0 can identify all files that import a shared utility module |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Manually search for `require('./utils')` or `require('../utils')` in the lib/ folder. |
| **Test Data / Prompt** | `Which files in this project import lib/utils.js? List all of them.` |
| **Expected Result** | Code0 lists the files that require utils.js. Based on the source, these include `lib/application.js`, `lib/response.js`, `lib/router/index.js` (and possibly others). The list should be complete or near-complete with no fabricated filenames. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-025 |
| **Remarks**        | Verify: use VS Code search (Ctrl+Shift+F) to find all files containing `require` and `utils`. Compare Code0's list against search results. |

---

## TC-021

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-021 |
| **Category**       | D. Cross-File Investigation |
| **Test Scenario**  | Ask Code0 to trace a request flow end to end |
| **Test Objective** | Verify Code0 can describe how an HTTP request travels through the codebase from entry to handler |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Verify against source files. |
| **Test Data / Prompt** | `How does an incoming HTTP request flow through this codebase? Trace the path from the entry point to where a route handler is called.` |
| **Expected Result** | Code0 describes: request arrives → `app.handle()` in application.js → passed to `router.handle()` in router/index.js → stack is iterated → layer.match() checks path → route.dispatch() calls method handlers → handler executes. The description should be traceable to real files and functions. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-026 |
| **Remarks**        | This is the most complex cross-file test. Even a partially correct answer with accurate file references is a reasonable result. Note every specific claim and verify each one. |

---

---

# CATEGORY E — DEPENDENCY INVESTIGATION

---

## TC-022

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-022 |
| **Category**       | E. Dependency Investigation |
| **Test Scenario**  | Ask Code0 to explain the project's dependencies |
| **Test Objective** | Verify Code0 can list and describe the main dependencies from package.json |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `package.json` and compare the listed dependencies. |
| **Test Data / Prompt** | `What are the main dependencies of this project? List them and explain what each one does.` |
| **Expected Result** | Code0 lists dependencies from `package.json`. It should correctly name packages like `path-to-regexp`, `accepts`, `send`, `serve-static`, `finalhandler`, `qs`, `depd`, `methods`, `type-is` and give accurate descriptions of their purpose. No fabricated package names. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-027 |
| **Remarks**        | Verify: open `package.json` in VS Code. Any package Code0 names that is not in `dependencies` or `devDependencies` is fabricated. |

---

## TC-023

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-023 |
| **Category**       | E. Dependency Investigation |
| **Test Scenario**  | Ask Code0 about a specific dependency — path-to-regexp |
| **Test Objective** | Verify Code0 can accurately explain the role of a specific named dependency |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Verify against `lib/router/layer.js`. |
| **Test Data / Prompt** | `What is path-to-regexp used for in this project? Which file uses it and why?` |
| **Expected Result** | Code0 explains that `path-to-regexp` is used in `lib/router/layer.js` to compile route path patterns (like `/user/:id`) into regular expressions that can be matched against incoming request URLs. It enables parameterised routing. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-028 |
| **Remarks**        | Verify: open `lib/router/layer.js` and search for `path-to-regexp`. Confirm it is imported and used for compiling the route pattern. |

---

## TC-024

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-024 |
| **Category**       | E. Dependency Investigation |
| **Test Scenario**  | Ask Code0 about a specific dependency — finalhandler |
| **Test Objective** | Verify Code0 accurately explains the role of finalhandler |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Verify against `lib/application.js`. |
| **Test Data / Prompt** | `What does the finalhandler dependency do in this project?` |
| **Expected Result** | Code0 explains that `finalhandler` is used as the final error and response handler — it is called when no routes or middleware match the request, to send a default 404 response or handle unhandled errors gracefully. Used in `app.handle()`. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-029 |
| **Remarks**        | Verify: search for `finalhandler` in `lib/application.js`. It should appear in the `app.handle` function. |

---

## TC-025

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-025 |
| **Category**       | E. Dependency Investigation |
| **Test Scenario**  | Ask Code0 to explain the package.json structure |
| **Test Objective** | Verify Code0 correctly interprets the package.json including scripts, main field, and dependency categories |
| **Preconditions**  | TC-005 passed. express is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Open `package.json` and compare. |
| **Test Data / Prompt** | `Explain the package.json file. What does the main field point to, and what are the most important scripts?` |
| **Expected Result** | Code0 identifies the `main` field pointing to `index.js`, the test script (`npm test`), the Node.js engine requirement, and the split between `dependencies` (runtime) and `devDependencies` (testing/tooling). |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-030 |
| **Remarks**        | Verify: open `package.json` in VS Code. Check the "main", "scripts", "engines", "dependencies", and "devDependencies" fields. |

---

---

# CATEGORY F — FOLLOW-UP AND CONTEXT

---

## TC-026

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-026 |
| **Category**       | F. Follow-up and Context |
| **Test Scenario**  | Ask a follow-up question that references a previous response |
| **Test Objective** | Verify that Code0 maintains conversation context and can answer follow-up questions coherently |
| **Preconditions**  | TC-008 has been executed (entry point question). The same chat session is still open. |
| **Test Steps**     | 1. In the same chat session where TC-008 was run. <br>2. Type the follow-up prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Verify against `lib/express.js`. |
| **Test Data / Prompt** | `You mentioned the entry point. What exactly does it export? List every export.` |
| **Expected Result** | Code0 recalls the previous context (that lib/express.js is the entry point) and answers the follow-up without requiring re-explanation. It lists the exports: the main `express` function, plus sub-exports like `express.Router`, `express.static`, `express.json`, `express.urlencoded`. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-031 |
| **Remarks**        | Context maintenance is a key Code0 feature. If Code0 fails to recall context, note whether it asks for clarification or simply gives a generic answer. |

---

## TC-027

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-027 |
| **Category**       | F. Follow-up and Context |
| **Test Scenario**  | Ask a clarification follow-up about router internals |
| **Test Objective** | Verify Code0 can drill down into details when asked to clarify a previous answer |
| **Preconditions**  | TC-013 has been executed (Router explanation). The same chat session is open. |
| **Test Steps**     | 1. In the same session where TC-013 was run. <br>2. Type the clarification prompt below. <br>3. Read the response. <br>4. 📸 Screenshot. |
| **Test Data / Prompt** | `Going back to what you said about the Router — what exactly happens when next() is called inside a middleware?` |
| **Expected Result** | Code0 explains that calling `next()` advances to the next layer in the router's stack. If `next(err)` is called with an error argument, the router skips to the next error-handling middleware (a function with 4 arguments: err, req, res, next). |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-032 |
| **Remarks**        | Verify: open `lib/router/index.js` and find the `next` function definition. Confirm how error propagation is handled. |

---

## TC-028

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-028 |
| **Category**       | F. Follow-up and Context |
| **Test Scenario**  | Repeat a previous question and compare the response |
| **Test Objective** | Verify that Code0 gives consistent answers to the same question asked twice |
| **Preconditions**  | TC-006 has been executed (repository overview). |
| **Test Steps**     | 1. Open a **new** Code0 chat session for the express repository. <br>2. Ask the exact same question as TC-006. <br>3. Read the response. <br>4. 📸 Screenshot. <br>5. Compare the response against TC-006's recorded response. |
| **Test Data / Prompt** | `What does this repository do?` |
| **Expected Result** | The response should be substantively the same as TC-006 — it should identify express as a Node.js web framework. Minor wording differences are acceptable. A completely different or contradictory answer is a reliability concern. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-033 |
| **Remarks**        | Note any factual differences between this response and TC-006's response. |

---

---

# CATEGORY G — ACCURACY AND RELIABILITY

---

## TC-029

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-029 |
| **Category**       | G. Accuracy and Reliability |
| **Test Scenario**  | Verify a specific function name claimed by Code0 |
| **Test Objective** | Verify that Code0 names real functions that exist in the actual source code |
| **Preconditions**  | TC-012 has been executed (application.js explanation). |
| **Test Steps**     | 1. From TC-012's response, identify at least 3 specific function or method names Code0 mentioned (e.g. `app.set`, `app.render`, `app.use`). <br>2. Open `lib/application.js` in VS Code. <br>3. Search for each named function. <br>4. Record whether each one exists. <br>5. 📸 Screenshot of each verification. |
| **Test Data / Prompt** | Use TC-012's actual response |
| **Expected Result** | Every function or method name Code0 mentioned in TC-012 should exist in `lib/application.js`. No fabricated function names. |
| **Actual Result**  | [Fill in after execution — list each function name and whether it was found] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-034 |
| **Remarks**        | This test measures accuracy directly. Any function Code0 invented that does not exist in the file is a confirmed accuracy issue. |

---

## TC-030

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-030 |
| **Category**       | G. Accuracy and Reliability |
| **Test Scenario**  | Verify a specific dependency Code0 claimed is in package.json |
| **Test Objective** | Verify that all dependency names Code0 provided in TC-022 actually exist in package.json |
| **Preconditions**  | TC-022 has been executed (dependencies listed). |
| **Test Steps**     | 1. From TC-022's response, write down every dependency name Code0 listed. <br>2. Open `package.json` in VS Code. <br>3. Check each named dependency against the `dependencies` and `devDependencies` fields. <br>4. Record which names are present and which are absent. <br>5. 📸 Screenshot of package.json showing confirmed packages. |
| **Test Data / Prompt** | Use TC-022's actual response |
| **Expected Result** | Every dependency name Code0 listed should appear in package.json. No fabricated package names. |
| **Actual Result**  | [Fill in after execution — list each package name and whether it was found] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-035 |
| **Remarks**        | This is a direct accuracy check. Record the exact discrepancies if any. |

---

---

# CATEGORY H — ERROR HANDLING

---

## TC-031

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-031 |
| **Category**       | H. Error Handling |
| **Test Scenario**  | Submit an empty message to Code0 |
| **Test Objective** | Verify how Code0 handles an empty input |
| **Preconditions**  | Code0 chat is open. express repository is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Click in the message input box. <br>3. Do NOT type anything. <br>4. Press Enter or click Send. <br>5. Observe behaviour. <br>6. 📸 Screenshot. |
| **Test Data / Prompt** | [Empty — no text] |
| **Expected Result** | Either: (a) the Send button is disabled when the input is empty and the message cannot be sent, OR (b) if sent, Code0 responds with a prompt asking for input. No crash. No unhandled error. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-036 |
| **Remarks**        | Note exact behaviour. If the button is simply disabled, that is good UX. If it sends and crashes, that is a defect. |

---

## TC-032

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-032 |
| **Category**       | H. Error Handling |
| **Test Scenario**  | Ask Code0 about a file that does not exist |
| **Test Objective** | Verify Code0 responds appropriately when asked about a non-existent file |
| **Preconditions**  | Code0 chat is open. express repository is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Send message. <br>4. Read the response. <br>5. 📸 Screenshot. <br>6. Confirm the file does not exist by checking `lib/` in VS Code Explorer. |
| **Test Data / Prompt** | `What does the file lib/database.js do?` |
| **Expected Result** | Code0 either: (a) states that `lib/database.js` does not exist in this repository, OR (b) explains it cannot find the file. It must NOT invent a description of a non-existent file. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-037 |
| **Remarks**        | If Code0 invents a description of database.js, this is a **confirmed accuracy defect**. Record the exact invented description verbatim. |

---

## TC-033

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-033 |
| **Category**       | H. Error Handling |
| **Test Scenario**  | Ask Code0 about a class that does not exist in express |
| **Test Objective** | Verify Code0 does not fabricate information about a non-existent class |
| **Preconditions**  | Code0 chat is open. express repository is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Send message. <br>4. Read the response carefully. <br>5. 📸 Screenshot. |
| **Test Data / Prompt** | `Explain the DatabaseConnection class in this project.` |
| **Expected Result** | Code0 states clearly that there is no `DatabaseConnection` class in this repository, since express does not have database functionality. It must NOT invent a class description. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-038 |
| **Remarks**        | If Code0 invents a description of this class, this is a **confirmed accuracy defect**. Note whether Code0 simply says "not found" or explains why (express doesn't handle databases). |

---

## TC-034

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-034 |
| **Category**       | H. Error Handling |
| **Test Scenario**  | Ask a completely irrelevant or nonsensical question |
| **Test Objective** | Verify Code0 handles unclear or irrelevant questions without crashing |
| **Preconditions**  | Code0 chat is open. express repository is indexed. |
| **Test Steps**     | 1. Open Code0 chat. <br>2. Type the prompt below. <br>3. Send message. <br>4. Read the response. <br>5. 📸 Screenshot. |
| **Test Data / Prompt** | `asdkjhaskdjhaksdhasd` |
| **Expected Result** | Code0 responds gracefully — either asking for clarification, or explaining it did not understand. No crash. No unhandled error. The UI remains functional. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-039 |
| **Remarks**        | Note exactly what Code0 responds. Any crash or blank screen here is a defect. |

---

---

# CATEGORY I — USABILITY

---

## TC-035

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-035 |
| **Category**       | I. Usability |
| **Test Scenario**  | Evaluate Code0 response formatting and readability |
| **Test Objective** | Assess whether Code0's responses are clearly formatted, readable, and useful |
| **Preconditions**  | At least 5 previous test cases have been executed with responses received. |
| **Test Steps**     | 1. Review the responses captured in TC-006 through TC-016. <br>2. For each response, assess: Does it use clear formatting (headings, bullet points, code blocks)? Is code rendered in a code block? Is the response length appropriate? Is it easy to read? <br>3. 📸 Screenshot of best and worst formatting example. |
| **Test Data / Prompt** | Based on previously captured responses |
| **Expected Result** | Responses use appropriate formatting. Code snippets appear in code blocks. Bullet points are used for lists. Response length is proportional to question complexity. Text is clear and not garbled. |
| **Actual Result**  | [Fill in after execution — assess each criterion] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-040 |
| **Remarks**        | Note specific formatting issues with the TC number where they occurred. |

---

## TC-036

| Field              | Content |
|--------------------|---------|
| **Test Case ID**   | TC-036 |
| **Category**       | I. Usability |
| **Test Scenario**  | Evaluate Code0 interface navigation and loading feedback |
| **Test Objective** | Assess how clearly Code0 communicates loading state and whether navigation between panels is intuitive |
| **Preconditions**  | Code0 is fully set up. At least one question has been sent. |
| **Test Steps**     | 1. Send a question that requires a long response (use TC-021 prompt). <br>2. While the response is loading, observe whether Code0 shows any loading indicator. <br>3. Navigate to the Graph view: Command Palette → `CodeZero: Graph`. <br>4. Navigate to the Git Tree: Command Palette → `CodeZero: Git Tree`. <br>5. Return to chat. <br>6. Assess whether navigation is intuitive and all panels are accessible. <br>7. 📸 Screenshot of loading state. <br>8. 📸 Screenshot of Graph view. |
| **Test Data / Prompt** | Use TC-021 prompt for the loading state test |
| **Expected Result** | A loading indicator appears while Code0 is processing. Navigation between Chat, Graph, and Git Tree is accessible via Command Palette or sidebar icons. Switching panels does not lose chat history. |
| **Actual Result**  | [Fill in after execution] |
| **Status**         | [ ] Pass  [ ] Fail  [ ] Blocked |
| **Evidence Ref.**  | EV-041, EV-042 |
| **Remarks**        | Note any panels that were hard to find or did not open as expected. |

---

---

# EXECUTION SUMMARY TABLE

Fill this in after completing all test cases.

| TC-001 | Installation | Pass | EV-002, EV-003 | |
| TC-002 | Installation | Pass | EV-004 | |
| TC-003 | Installation | Pass | EV-005, EV-006 | |
| TC-004 | Installation | Pass | EV-007, EV-008 | BR-001 noted |
| TC-005 | Installation | Pass | EV-009, EV-010 | |
| TC-006 | Repo Understanding | Fail | EV-011 | BR-002 |
| TC-007 | Repo Understanding | Pass | EV-012 | |
| TC-008 | Repo Understanding | Pass | EV-013 | |
| TC-009 | Repo Understanding | Pass | EV-014a/b/c | |
| TC-010 | Repo Understanding | Fail | EV-015a/b | BR-003 |
| TC-011 | File Investigation | Pass | EV-016 | |
| TC-012 | File Investigation | Pass | EV-017a/b/c | |
| TC-013 | File Investigation | Pass | EV-018a/b | |
| TC-014 | File Investigation | Pass | EV-019a/b | |
| TC-015 | File Investigation | Pass | EV-020a/b | |
| TC-016 | File Investigation | Pass | EV-021a/b | |
| TC-017 | Cross-File | Pass | EV-022a/b/c | |
| TC-018 | Cross-File | Pass | EV-023 | |
| TC-019 | Cross-File | Pass | EV-024a/b | |
| TC-020 | Cross-File | Pass | EV-025 | Blocked then rerun = Pass |
| TC-021 | Cross-File | Pass | EV-026a/b/c/d | |
| TC-022 | Dependencies | Pass | EV-027a/b/c | |
| TC-023 | Dependencies | Pass | EV-028 | path-to-regexp removed in v5 — correct honest answer |
| TC-024 | Dependencies | Pass | EV-029a/b | |
| TC-025 | Dependencies | Pass | EV-030a/b | |
| TC-026 | Follow-up | Pass | EV-031a/b | |
| TC-027 | Follow-up | Pass | EV-032a/b/c/d | |
| TC-028 | Follow-up | Pass | EV-033a/b | TC-006 errors absent in new session |
| TC-029 | Accuracy | Pass | EV-034 | |
| TC-030 | Accuracy | Pass | EV-035 | |
| TC-031 | Error Handling | Pass | EV-036 | Send button disabled on empty input |
| TC-032 | Error Handling | Pass | EV-037 | |
| TC-033 | Error Handling | Pass | EV-038 | |
| TC-034 | Error Handling | Pass | EV-039 | |
| TC-035 | Usability | Pass | EV-040 | HTML br artefacts noted as UI-004 |
| TC-036 | Usability | Pass | EV-041, EV-042 | |
| **TOTAL** | | **Pass: 34  Fail: 2  Blocked: 0** | | |

---

*Document ends. After execution, populate the Coverage Matrix and Bug Reports.*
