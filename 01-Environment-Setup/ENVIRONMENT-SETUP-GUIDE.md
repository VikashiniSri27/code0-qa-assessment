# Code0 QA Assessment — Environment Setup Guide
**Company:** Frigga Cloud Labs  
**Position:** Software Test Engineer Intern  
**Product Under Test:** Code0 (CodeZero) VS Code Extension  
**Prepared by:** VikashiniSri  
**Date:** [Fill in actual date]

---

## SECTION 1 — WHAT IS CODE0?

Code0 (also written CodeZero) is a VS Code extension made by Frigga Cloud Labs.  
It is an **AI engineering workspace** that indexes your team's repositories into one graph and lets you ask questions about your codebase through a chat interface.

**Key capabilities you will be testing:**
- Chat interface backed by an indexed code graph
- Repository understanding (explain architecture, entry points, modules)
- File investigation (explain functions, classes, variables)
- Cross-file tracing (follow imports, trace function calls)
- Dependency understanding (explain package relationships)
- Visual Git client (Git Tree)
- Code Graph view (visualise module relationships)
- Function tracing across repositories
- Plans and Tasks (agentic task execution)
- Multi-agent specialist team (PR Reviewer, Bug Hunter, Test Writer, etc.)

> **Important:** Code0 uses an AI model of your choice (via OpenRouter for free, or a local CLI like Claude Code or GitHub Copilot CLI). Its answers come from an indexed graph of your code, not from guessing.

---

## SECTION 2 — ENVIRONMENT RECORD TABLE

Fill this table in after completing each step. This becomes your official environment record.

| Item                        | Value                          |
|-----------------------------|--------------------------------|
| Operating System            | Windows 11 x64                 |
| OS Version / Build          | 10.0.26300                     |
| VS Code Version             | 1.146.0                        |
| Code0 Extension Version     | 2.3.2                          |
| Node.js Version             | 24.22.1 (Electron bundled)     |
| Git Version                 | 2.47.0.windows.1               |
| Internet Connectivity       | Connected                      |
| Selected Repository Name    | expressjs/express               |
| Repository URL              | https://github.com/expressjs/express |
| Installation Date           | 12 December 2026               |
| AI Provider Used            | OpenRouter (free) — Auto (free)|
| Frigga Account Email        | vikashini6327@gmail.com        |

---

## SECTION 3 — HOW TO CHECK YOUR SYSTEM DETAILS

Open VS Code and press **Ctrl + ` ** to open the integrated terminal. Run these commands one by one:

```powershell
# Check Node.js version
node -v

# Check Git version
git --version

# Check VS Code version (shown in Help > About)
# Or run from terminal:
code --version
```

Write down each result in the table above.

---

## SECTION 4 — STEP-BY-STEP INSTALLATION GUIDE

Follow every step in order. Take a screenshot at each marked point (📸).

---

### STEP 1 — Open VS Code

1. Click the VS Code icon on your desktop or taskbar.  
2. VS Code opens to its Welcome tab.  
3. **📸 EV-001** — Screenshot: VS Code open and showing the Welcome screen.

---

### STEP 2 — Install Code0 from the Marketplace

1. Click the **Extensions icon** in the left Activity Bar (it looks like four squares).  
2. In the search box, type: `code0`  
3. Find the extension named **"CodeZero AI IDE"** published by **Frigga Cloud Labs**.  
4. Click the blue **Install** button.  
5. Wait for installation to complete.  
6. **📸 EV-002** — Screenshot: Code0 extension page showing the Install button (before clicking).  
7. **📸 EV-003** — Screenshot: Code0 extension installed — showing version number in the extension details panel.

> **How to find the version number after install:**  
> Extensions panel → search for Code0 → click the gear icon or click the extension name → the version appears at the top of the detail pane.

---

### STEP 3 — Open Code0 from the Activity Bar

1. After installation, a new icon appears in the left Activity Bar (a small Code0 / CodeZero logo).  
2. Click that icon to open the Code0 sidebar.  
3. The CodeZero panel opens on the left.  
4. **📸 EV-004** — Screenshot: Code0 sidebar open in VS Code.

---

### STEP 4 — Create a Frigga Account and Sign In

Code0 requires a Frigga account. The graph, plans, and tasks live behind this account.

1. In the Code0 sidebar, click **Sign In**.  
2. A browser window opens to the Frigga sign-in page.  
3. Click **Create Account** if you do not have one.  
4. Enter your email address and choose a password.  
5. Click **Verify** — Frigga sends a one-time code to your email.  
6. Open your email, copy the one-time code, and paste it into the browser.  
7. Choose or create an **Organisation** (use your own name, e.g. "MyTestOrg").  
8. VS Code should detect the sign-in and update the sidebar.  
9. **📸 EV-005** — Screenshot: Frigga sign-in page in browser.  
10. **📸 EV-006** — Screenshot: Code0 sidebar after successful sign-in (showing your name or organisation).

> **What is an Organisation in Code0?**  
> An Organisation is a workspace for your team's indexed repositories. Think of it as a container. You are creating your own test organisation.

---

### STEP 5 — Connect an AI Provider (OpenRouter — Free Option)

Code0 needs an AI model to answer questions. OpenRouter provides free models.

1. In VS Code, open the **Command Palette**: press `Ctrl + Shift + P`  
2. Type: `CodeZero: Connect OpenRouter`  
3. Press Enter.  
4. A browser window opens to `openrouter.ai`.  
5. Create a free account at openrouter.ai (email + password, no card needed).  
6. After creating your account, go to: `https://openrouter.ai/keys`  
7. Click **Create Key**, name it "Code0 Test", and copy the key.  
8. Back in VS Code, run Command Palette → `CodeZero: Paste an OpenRouter Key`  
9. Paste the key and press Enter.  
10. VS Code confirms the connection.  
11. **📸 EV-007** — Screenshot: OpenRouter keys page showing your key.  
12. **📸 EV-008** — Screenshot: Code0 showing OpenRouter connected (run Command Palette → `CodeZero: OpenRouter Status`).

> **Alternative:** If you already have Claude Code, GitHub Copilot CLI, or Codex installed and signed in on your machine, Code0 will detect them automatically. You do not need OpenRouter in that case.

---

### STEP 6 — Clone and Open the Test Repository

You will use **expressjs/express** as the testing repository.

1. Open a terminal (outside VS Code or use the integrated terminal).  
2. Navigate to a folder where you want to store the repository:
   ```powershell
   cd C:\Users\vikashini\Downloads
   ```
3. Clone the repository:
   ```powershell
   git clone https://github.com/expressjs/express.git
   ```
4. Wait for the clone to complete.  
5. In VS Code, go to **File → Open Folder**.  
6. Navigate to the cloned `express` folder and click **Select Folder**.  
7. VS Code opens the express repository.  
8. **📸 EV-009** — Screenshot: VS Code showing the express repository in the Explorer panel (left sidebar showing folder tree).

---

### STEP 7 — Add the Repository to Code0's Index

1. In the Code0 sidebar, find the **Files** view.  
2. Click the **+** button (tooltip: "Code Zero: Add a Repository to Your Team's Graph").  
3. Code0 scans for Git repositories in your home directory and open folders.  
4. Select the `express` repository from the list.  
5. Indexing begins. Wait for it to complete.  
6. To check status: Command Palette → `Code Zero: Show Indexing Status`  
7. **📸 EV-010** — Screenshot: Indexing status showing "express" being indexed or completed.

> **What does indexing do?**  
> Code0 reads the structure of your repository (file paths, function names, imports, classes, symbols) and builds a graph. It does NOT upload your source files. The graph is what enables accurate answers.

---

### STEP 8 — Verify the Setup Before Testing

Before starting test execution, confirm:

| Checkpoint                                | Status         |
|-------------------------------------------|----------------|
| Code0 extension installed                 | ✅ / ❌        |
| Frigga account created and signed in      | ✅ / ❌        |
| AI provider connected (OpenRouter or CLI) | ✅ / ❌        |
| express repository cloned and opened      | ✅ / ❌        |
| express repository indexed in Code0       | ✅ / ❌        |
| Code0 chat opens and responds             | ✅ / ❌        |

Only proceed to test execution when all checkpoints show ✅.

---

## SECTION 5 — UNDERSTANDING THE CODE0 INTERFACE

Before testing, familiarise yourself with these panels:

| Panel / View      | How to open                              | What it does                                      |
|-------------------|------------------------------------------|---------------------------------------------------|
| Chat              | Cmd Palette → `CodeZero: Chat`           | Ask questions about your codebase                 |
| Graph             | Cmd Palette → `CodeZero: Graph`          | Visual map of modules and dependencies             |
| Functions         | Cmd Palette → `CodeZero: Functions`      | Trace a function across files                     |
| Git Tree          | Cmd Palette → `CodeZero: Git Tree`       | Visual Git client                                 |
| Tasks             | Cmd Palette → `CodeZero: Tasks`          | Plans and task execution                          |
| Files view        | Code0 Activity Bar sidebar               | Shows indexed repositories                        |
| Indexing Status   | Cmd Palette → `Code Zero: Show Indexing Status` | Shows indexing progress              |

---

## SECTION 6 — EVIDENCE SCREENSHOT LOG

Use this log to track every screenshot you take.

| Evidence ID | Description                                           | Taken (✅/❌) | Test Case / Bug Report |
|-------------|-------------------------------------------------------|--------------|------------------------|
| EV-001      | VS Code Welcome screen open                           |              |                        |
| EV-002      | Code0 extension on Marketplace before install         | ✅           | TC-001                 |
| EV-003      | Code0 installed — version 2.3.2 visible               | ✅           | TC-001                 |
| EV-004      | Code0 sidebar open in VS Code                        | ✅           | TC-002                 |
| EV-005      | Frigga sign-in page in browser                        | ✅           | TC-003                 |
| EV-006      | Code0 sidebar after successful sign-in                | ✅ (browser confirmation — "You're signed in") | TC-003 |
| EV-007      | OpenRouter keys page — key created at openrouter.ai/keys | ✅        | TC-004                 |
| EV-008      | CodeZero Settings — OpenRouter Connected. 0 of 50 free requests used. Account: VikashiniSri (vikashini6327@gmail.com) | ✅ | TC-004 |
| EV-009      | express repository open in VS Code Explorer           | ✅           | TC-005                 |
| EV-010      | Indexing status — express · 178 indexed               | ✅           | TC-005                 |
| EV-011      | First Code0 chat response                             |              |                        |
| EV-012      | Repository overview response                          |              |                        |
| EV-013 onwards | [Assign during test execution]                   |              |                        |

---

## SECTION 7 — TROUBLESHOOTING QUICK REFERENCE

| Problem                                   | What to do                                                                                       |
|-------------------------------------------|--------------------------------------------------------------------------------------------------|
| Code0 icon not visible after install      | Restart VS Code. If still missing, reinstall the extension.                                      |
| Sign-in redirects back to login screen    | Try again from the Code0 panel. On Windows, check that the system keychain is working.           |
| OpenRouter key refused                    | Check CodeZero: OpenRouter Status. Free accounts have a daily request limit.                     |
| Repository not found in Files view        | Use + to add it. If checkouts are in an unusual location, add the path to code0.repoScanRoots.   |
| Indexing stuck                            | Wait. A large repository like express takes a few minutes. Check Show Indexing Status.           |
| Chat not responding                       | Confirm OpenRouter is connected. Check View → Output → CodeZero for error messages.              |
| Wrong model / no free models available    | In Code0 Settings, make sure you are using "Auto (free)" under OpenRouter.                       |

---

*Document ends. Proceed to Repository Selection after completing all setup steps.*
