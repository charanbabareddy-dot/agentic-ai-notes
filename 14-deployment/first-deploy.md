# 14 · From Laptop to Live Link: Your First Deployment

![First deployment overview](../images/14-first-deploy.png)

The practical path for putting a small AI app online for the first time: preparing the project, protecting keys, using Git and GitHub, deploying a Streamlit app on a free host, testing it, fixing it and adding basic CI. The [main Deployment page](README.md) explains the bigger picture (Docker, scaling, IaC, rollouts); this page is the hands-on first step.

> **Status:** 📘 Concepts learned · theory notes with short command and config illustrations. Streamlit Community Cloud is used as the example host because it is free and simple. Platform screens, limits and package versions change often; check the current docs before you deploy.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to Deployment](README.md) · [← All topics](../README.md)

## Contents
1. [Why "it works on my laptop" is not enough](#1-why-it-works-on-my-laptop-is-not-enough)
2. [Prepare the project](#2-prepare-the-project)
3. [Virtual environments and requirements.txt](#3-virtual-environments-and-requirementstxt)
4. [Configuration and secrets](#4-configuration-and-secrets)
5. [.gitignore: stop accidents before they happen](#5-gitignore-stop-accidents-before-they-happen)
6. [The Git workflow: add, commit, push](#6-the-git-workflow-add-commit-push)
7. [Repository visibility vs app visibility](#7-repository-visibility-vs-app-visibility)
8. [Deploying a Streamlit app on Streamlit Community Cloud](#8-deploying-a-streamlit-app-on-streamlit-community-cloud)
9. [Build, startup and runtime: where things break](#9-build-startup-and-runtime-where-things-break)
10. [Smoke testing the live app](#10-smoke-testing-the-live-app)
11. [Reading logs and fixing problems](#11-reading-logs-and-fixing-problems)
12. [Updating a live app](#12-updating-a-live-app)
13. [🔭 Basic CI with GitHub Actions](#13--basic-ci-with-github-actions)
14. [A live link is not production ready](#14-a-live-link-is-not-production-ready)
15. [Cheat sheet](#15-cheat-sheet)

---

## 1. Why "it works on my laptop" is not enough

**What it is**
Deployment means making your app run somewhere your users can reach it. Your laptop has things the cloud machine does not: packages you installed months ago, a `.env` file, your Python version, your file paths. The first deployment usually fails because of one of these hidden assumptions.

**How it works**
```mermaid
flowchart LR
    L["Your laptop<br/>packages · .env · paths"]:::box --> G["GitHub<br/>code only"]:::box
    G --> C["Cloud host<br/>fresh machine"]:::hi
    C --> U["Users open<br/>a public URL"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The cloud host starts from an empty machine. It only knows what is in your repository plus the settings you give it.

| On your laptop | On the cloud host |
|---|---|
| Your own Python install | The Python version you select |
| Packages you installed by hand | Only packages listed in `requirements.txt` |
| `.env` file with keys | The platform's secrets settings |
| `C:\Users\you\data.csv` or `/Users/you/...` | Only files inside the repo, using relative paths |
| `streamlit run app.py` typed by you | The platform starts the entry file you chose |

**Example**
A RAG chatbot reads `/Users/you/docs/policy.pdf`. Locally it works. In the cloud that path does not exist, so the app crashes on startup.

**Where it's used**
Every first deployment of a demo, a portfolio project or an internal tool.

**Common mistake**
Testing only in the environment where you built the app. Test in a fresh virtual environment before you deploy.

**Interview questions**
1. **Q:** What is deployment? **A:** Making an application run in an environment where its intended users can reach it.
2. **Q:** Why do apps that work locally fail in the cloud? **A:** Hidden local assumptions: missing packages, keys, Python version or absolute paths.
3. **Q:** What does a cloud host know about your app? **A:** Only the repo contents and the settings and secrets you configure.
4. **Q:** How do you catch these problems early? **A:** Install and run the app in a clean virtual environment first.
5. **Q:** Absolute or relative paths for project files? **A:** Relative to the project folder.

**In one line**
The cloud starts empty; anything your app needs must be written down or configured.

---

## 2. Prepare the project

**What it is**
Before deploying, make the folder easy for a machine to understand: one clear entry file, a dependency list, an example config file, ignored secrets, and tests.

**How it works**
A deployment-ready layout for a small agent app:

```text
my-agent-app/
├── app.py              ← entry point (Streamlit UI)
├── agent.py            ← agent workflow
├── tools.py            ← tool functions
├── settings.py         ← reads config from env or platform secrets
├── requirements.txt    ← packages the host must install
├── .env.example        ← variable NAMES only, no real values
├── .gitignore          ← keeps secrets and junk out of Git
├── README.md           ← what it does, how to run, limits
├── sample_data/        ← synthetic test files only
└── tests/              ← automated checks
```

| File | Why the host needs it |
|---|---|
| `app.py` | The platform must know which file to start |
| `requirements.txt` | The platform installs exactly these packages |
| `settings.py` | One place to read keys and model names |
| `.env.example` | Tells others which variables to set |
| `tests/` | Lets you check changes before they go live |

**Example**
Keeping all configuration in `settings.py` means switching from a local `.env` to cloud secrets changes one file, not ten.

**Where it's used**
Any repo you plan to deploy or show to recruiters.

**Common mistake**
Spreading `os.getenv("API_KEY")` calls across many files. When the config source changes, something breaks silently.

**Interview questions**
1. **Q:** What is an entry point? **A:** The file the platform runs to start the app, such as `app.py`.
2. **Q:** Why keep a `.env.example`? **A:** It documents required variable names without exposing values.
3. **Q:** Why centralize configuration? **A:** One place to change, test and secure settings.
4. **Q:** What data belongs in a public demo repo? **A:** Synthetic sample data only.
5. **Q:** What should a deployment README include? **A:** Purpose, setup, required variables, how to run, known limits.

**In one line**
A clean folder is the first deployment step.

---

## 3. Virtual environments and requirements.txt

**What it is**
A **virtual environment** is a private package box for one project. `requirements.txt` is the shopping list the cloud host uses to fill its own box.

**How it works**
```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

# Windows PowerShell
py -m venv .venv
.\.venv\Scripts\Activate.ps1

# both
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Pinning versions makes builds repeatable:

```text
streamlit==<version you tested>
langgraph==<version you tested>
```

Use `pip freeze` to see what is installed, but do not paste its whole output blindly: it includes many sub-packages. List the packages your code imports and pin the versions you actually tested.

**Example**
You installed `pypdf` once for an experiment and forgot. Locally the app works; in the cloud it fails with `ModuleNotFoundError: No module named 'pypdf'`. Fix: add it to `requirements.txt`.

**Where it's used**
Every Python project, locally and in CI and cloud builds.

**Common mistake**
Installing packages globally and never creating a venv. You cannot tell what your project really needs.

**Interview questions**
1. **Q:** Why use a virtual environment? **A:** To isolate each project's packages and versions.
2. **Q:** What does `requirements.txt` do in deployment? **A:** Tells the host which packages to install.
3. **Q:** Why pin versions with `==`? **A:** Reproducible builds; a new release cannot break you unexpectedly.
4. **Q:** What does `ModuleNotFoundError` in the cloud usually mean? **A:** A package is missing from `requirements.txt`.
5. **Q:** Can a pinned version still fail? **A:** Yes, if it does not support the host's Python version.

**In one line**
If it is not in `requirements.txt`, the cloud does not have it.

---

## 4. Configuration and secrets

**What it is**
**Configuration** is any value that changes between environments (model name, timeout). A **secret** is configuration that must stay private (API keys, tokens). Both live outside the code.

**How it works**
```mermaid
flowchart LR
    S["settings.py"]:::hi
    E["Local: .env file<br/>(never committed)"]:::box --> S
    P["Cloud: platform secrets<br/>(Streamlit Secrets)"]:::box --> S
    S --> A["Agent code reads<br/>settings, not keys"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

`.env.example` (safe to commit):
```dotenv
LLM_PROVIDER=gemini
LLM_API_KEY=your-api-key-here
LLM_MODEL=your-model-name
LLM_TIMEOUT=30
```

Streamlit Community Cloud secrets are typed in the app settings in TOML format:
```toml
LLM_PROVIDER = "gemini"
LLM_API_KEY = "your-api-key-here"
LLM_MODEL = "your-model-name"
```

A simple `settings.py` that works in both places:
```python
import os
import streamlit as st
from dotenv import load_dotenv        # pip install python-dotenv

load_dotenv()                         # local: copies .env values into the environment

def get_setting(name, default=None):
    try:
        if name in st.secrets:          # cloud: Streamlit Secrets
            return st.secrets[name]
    except Exception:                    # no secrets file locally
        pass
    return os.getenv(name, default)     # local: value from .env
```

**Example**
The same code runs on your Mac with `.env` and on Streamlit Cloud with Secrets. Nothing in `agent.py` changes.

**Where it's used**
Every app that calls an LLM API, database or third-party service.

**Common mistake**
Pasting a key into a notebook, screenshot or README "just for testing". If a key is exposed anywhere, **revoke it and create a new one first**, then clean up.

**Interview questions**
1. **Q:** Difference between config and secrets? **A:** Secrets are config that must stay private.
2. **Q:** Where do keys go locally and in the cloud? **A:** A git-ignored `.env` locally; the platform's secret store in the cloud.
3. **Q:** What is the first step after a key leak? **A:** Revoke or rotate the key.
4. **Q:** Can app code leak secrets even if they are stored safely? **A:** Yes, by printing them in logs, UI or error messages.
5. **Q:** Why read settings through one function? **A:** The source can change (env, secrets, vault) without touching the rest of the code.

**In one line**
Code reads settings; settings come from outside the code.

---

## 5. .gitignore: stop accidents before they happen

**What it is**
`.gitignore` lists files Git should never track: secrets, virtual environments, caches and generated files.

**How it works**
```gitignore
# secrets
.env
.env.*
!.env.example
.streamlit/secrets.toml

# environments and caches
.venv/
venv/
__pycache__/
*.py[cod]
.pytest_cache/
```
`.env.*` ignores every env variant; the `!` line makes an exception for the safe example file. Order matters: the exception must come after the rule it overrides.

**Example**
Before your first commit, run `git status`. If `.env` or `.venv/` appears in the list, fix `.gitignore` before committing.

**Where it's used**
Every repository, from day one.

**Common mistake**
Thinking `.gitignore` removes a file that was already committed. It does not. The key is still in Git history. Revoke the key, then remove the file from tracking (`git rm --cached .env`) and, if needed, clean the history.

**Interview questions**
1. **Q:** What does `.gitignore` do? **A:** Stops Git from tracking matching files.
2. **Q:** Why `!.env.example`? **A:** To allow the safe template while ignoring real env files.
3. **Q:** Does adding a file to `.gitignore` remove it from history? **A:** No.
4. **Q:** Why ignore `.venv/`? **A:** It is large, machine-specific and rebuilt from `requirements.txt`.
5. **Q:** What should you check before every commit? **A:** `git status`, for secrets or unwanted files.

**In one line**
`.gitignore` prevents leaks; it cannot undo them.

---

## 6. The Git workflow: add, commit, push

**What it is**
**Git** records versions of your project on your machine. **GitHub** stores a copy online so others (and cloud hosts) can access it.

**How it works**
```mermaid
flowchart TB
    W["Working folder<br/>files you edit"]:::box -->|git add| S["Staging area<br/>chosen changes"]:::box
    S -->|git commit| R["Local repository<br/>saved snapshot"]:::hi
    R -->|git push| H["GitHub<br/>remote copy"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

First time:
```bash
git init
git add .
git status                      # check: no .env, no .venv
git commit -m "Initial version of support agent"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

Every later change:
```bash
git status
git add .
git commit -m "Add guardrail for refund requests"
git push
```

| Command | What it really does |
|---|---|
| `git add` | Selects changes for the next snapshot. Nothing is uploaded. |
| `git commit` | Saves the snapshot **on your machine**. |
| `git push` | Sends your commits to GitHub. |
| `git log --oneline` | Shows the history of snapshots. |
| `git remote -v` | Shows which GitHub repo you push to. |

**Example**
You commit three times but forget to push. Your cloud app still shows the old version, because the host reads GitHub, not your laptop.

**Where it's used**
All professional software work; cloud hosts deploy from it.

**Common mistake**
Thinking `git commit` uploads code. Only `git push` does.

**Interview questions**
1. **Q:** Git vs GitHub? **A:** Git is the version control tool; GitHub hosts repositories online.
2. **Q:** `git commit` vs `git push`? **A:** Commit saves locally; push sends commits to the remote.
3. **Q:** What is the staging area? **A:** The set of changes chosen for the next commit.
4. **Q:** What makes a good commit message? **A:** A short, clear description of what changed and why.
5. **Q:** Why does the cloud app not show my change? **A:** Often the commit was never pushed, or it was pushed to a different branch.

**In one line**
Add selects, commit saves, push shares.

---

## 7. Repository visibility vs app visibility

**What it is**
Two separate access decisions: who can see your **code** (GitHub repo visibility) and who can use your **running app** (host's app visibility).

**How it works**

| | Private repo | Public repo |
|---|---|---|
| **Restricted app** | Code and app both limited | Code open, app limited |
| **Public app** | Anyone can use the app; code stays private | Everything open |

A host needs permission to read a private repo. Making the app public does **not** make the repo public, and it does not reveal secrets through normal use.

**Example**
A recruiter opens your public demo link on their phone without logging in. Your source code and API key are not visible to them, unless your app prints them somewhere.

**Where it's used**
Portfolio demos, client previews, internal tools.

**Common mistake**
Making a demo public and forgetting that **every visitor spends your API credits**. Set a usage limit on the key, add simple rate limits, or keep the app restricted.

**Interview questions**
1. **Q:** Does a public app expose a private repo? **A:** No, they are separate settings.
2. **Q:** Why does a host need GitHub authorization? **A:** To read the code from a private repository.
3. **Q:** Risk of a public LLM demo? **A:** Unknown users consume your API quota and money.
4. **Q:** How do you limit that risk? **A:** Spending limits on the key, rate limits, or restricted access.
5. **Q:** Can a public app still leak secrets? **A:** Yes, if code shows them in the UI, logs or errors.

**In one line**
Code access and app access are two different doors.

---

## 8. Deploying a Streamlit app on Streamlit Community Cloud

**What it is**
Streamlit Community Cloud is a free host for Streamlit apps. It reads your GitHub repo, installs packages, starts your entry file and gives you a `.streamlit.app` link.

**How it works**
```mermaid
flowchart LR
    A["Sign in with GitHub<br/>authorize repo access"]:::box --> B["Choose repo, branch,<br/>entry file"]:::box
    B --> C["Advanced settings:<br/>Python version + Secrets"]:::hi
    C --> D["Deploy: install<br/>requirements, start app"]:::box
    D --> E["Open URL,<br/>run smoke tests"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

| Setting | Example value |
|---|---|
| Repository | `USERNAME/support-agent` |
| Branch | `main` |
| Main file | `app.py` |
| Python version | The version you tested locally |
| Secrets | Your keys in TOML format |

Facts worth knowing (check the current docs, these can change):
- Pushing to the connected branch usually updates the app almost immediately; changing dependencies triggers a fuller rebuild.
- Apps with no traffic go to sleep after a period of inactivity and wake up when someone opens them.
- Resources are small. Fine for demos, not for heavy workloads.

**Example**
A small Streamlit chatbot gets a free public link you can put in a portfolio, without paying for a server.

**Where it's used**
Demos, prototypes, classroom projects, portfolio pieces. Real products usually move to a container platform or managed agent service ([main Deployment page](README.md)).

**Common mistake**
Choosing a different Python version in the cloud than the one you tested, then getting install errors you never saw locally.

**Interview questions**
1. **Q:** What three things does the host need to start the app? **A:** Repo and branch, entry file, and dependencies.
2. **Q:** Where do keys go on Streamlit Community Cloud? **A:** The app's Secrets settings, in TOML format.
3. **Q:** What happens when you push a new commit? **A:** The connected app updates or rebuilds.
4. **Q:** When is a free host the right choice? **A:** For demos and prototypes with light traffic.
5. **Q:** When would you move off it? **A:** When you need scaling, private networking, authentication, monitoring or an SLA.

**In one line**
Repo + entry file + requirements + secrets = a live demo link.

---

## 9. Build, startup and runtime: where things break

**What it is**
Deployment has stages. Knowing the stage of an error tells you where to look.

**How it works**
```mermaid
flowchart LR
    B["Build<br/>install packages"]:::box --> S["Startup<br/>run app.py, imports"]:::box
    S --> R["Runtime<br/>users click, model calls"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

| Problem | Usual stage |
|---|---|
| Package version not available, install fails | Build |
| Wrong repo, branch or entry file | Setup / build |
| `ModuleNotFoundError`, syntax error | Startup |
| Missing or misspelled secret | Startup or first model call |
| Model name not found, quota or timeout | Runtime |
| Wrong answer, wrong calculation | Runtime (business logic) |

**Example**
The app builds and opens, but the first question shows "API key required". The key name in Secrets is `GEMINI_KEY`, the code reads `GEMINI_API_KEY`. A runtime configuration bug, not a code bug.

**Where it's used**
Every deployment and every on-call debugging session.

**Common mistake**
Treating "deployment succeeded" as "the app works". A successful build only proves the app started.

**Interview questions**
1. **Q:** Three stages of a deployment? **A:** Build, startup, runtime.
2. **Q:** Where does a missing package fail? **A:** Usually at startup on import, or at build if it cannot install.
3. **Q:** Where does a quota error appear? **A:** At runtime, during model calls.
4. **Q:** Does a successful deploy prove correctness? **A:** No, it only proves the app started.
5. **Q:** Why classify errors by stage? **A:** It narrows down where to look and what to fix.

**In one line**
Build installs, startup imports, runtime reveals the logic bugs.

---

## 10. Smoke testing the live app

**What it is**
A **smoke test** is a short checklist you run right after deploying to confirm every main feature works in the real environment.

**How it works**
Write the tests before deploying. For an agent app:

| ID | Test | Input | Expected |
|---|---|---|---|
| S1 | App loads | Open URL | Page shows without errors |
| S2 | Simple question | A general question | Grounded answer returned |
| S3 | Tool path | A question that needs a tool | Tool runs, result shown |
| S4 | Missing data | Incomplete input file | Clear message, no crash |
| S5 | Guardrail | Out-of-scope or risky request | Safe refusal or human handoff |
| S6 | Trace | Open execution details | Steps, tools and sources visible |
| S7 | Fresh visitor | Incognito or another device | Access works as intended |

Record for each: input, expected, actual, pass or fail, and a screenshot reference.

**Example**
S7 catches the classic problem: the app works for you (logged in as owner) but a recruiter on mobile sees an access message because the app is still restricted.

**Where it's used**
After every deployment and every update.

**Common mistake**
Marking everything as passed because the home page loaded.

**Interview questions**
1. **Q:** What is a smoke test? **A:** A quick check that main features work after deployment.
2. **Q:** How is it different from a full eval? **A:** It checks that things run, not answer quality across many cases.
3. **Q:** Why test from a fresh browser? **A:** The owner's login can hide access problems.
4. **Q:** What do you record? **A:** Input, expected, actual, pass or fail, evidence.
5. **Q:** When do you repeat it? **A:** After every deployment or update.

**In one line**
Open is not working: test every main path.

---

## 11. Reading logs and fixing problems

**What it is**
**Logs** are the messages the platform and your app print while building and running. They are the first place to look when something fails.

**How it works**
A calm debugging routine:

1. Reproduce the problem.
2. Open the logs (on Streamlit Community Cloud: **Manage app** on the running app).
3. Find the **first** real error, not the last line.
4. Decide the type: build, config, access, API or logic.
5. Fix the smallest cause and test locally.
6. Commit, push, wait for the rebuild.
7. Repeat the smoke test.

| Symptom | Check |
|---|---|
| `ModuleNotFoundError` | `requirements.txt` |
| "API key required" | Secret name spelling |
| "Model not found" | Model name your account supports |
| Timeout or quota error | Provider limits, timeout setting |
| Visitor cannot open app | App visibility setting |
| New code not visible | Pushed? Right branch? Rebuild finished? |

**Example**
A long traceback ends with an error inside Streamlit. Scrolling up shows the first error: `KeyError: 'LLM_MODEL'`. The real fix is adding that secret.

**Where it's used**
Every production incident, at every company.

**Common mistake**
Changing five things at once. When it works, you do not know which change fixed it.

**Interview questions**
1. **Q:** First thing to check when a deploy fails? **A:** The logs, starting from the first meaningful error.
2. **Q:** Why fix one thing at a time? **A:** So you know what solved the problem.
3. **Q:** Why test locally before pushing a fix? **A:** Faster feedback and no broken redeploys.
4. **Q:** What should logs never contain? **A:** Secrets or personal data.
5. **Q:** What comes after the fix is deployed? **A:** Repeat the relevant smoke tests.

**In one line**
Read the first error, fix one cause, retest.

---

## 12. Updating a live app

**What it is**
Deployment is not one event; it is a loop you repeat for every change.

**How it works**
```mermaid
flowchart LR
    E["Edit locally"]:::box --> T["Run tests"]:::box
    T --> C["Commit + push"]:::box
    C --> R["Host rebuilds"]:::hi
    R --> L["Check logs"]:::box
    L --> S["Smoke test"]:::box
    S --> E
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
You improve a prompt. You run your eval set locally, push, wait for the rebuild, then rerun the smoke tests that touch that prompt.

**Where it's used**
Every maintained application.

**Common mistake**
Pushing directly to the live branch without running tests. For anything people depend on, use a separate branch and merge only after checks pass.

**Interview questions**
1. **Q:** Is deployment a one-time task? **A:** No, it repeats for every change.
2. **Q:** What triggers a redeploy on many hosts? **A:** A push to the connected branch.
3. **Q:** Why use a separate branch for risky changes? **A:** To test before it reaches users.
4. **Q:** What should you check after an update? **A:** Logs and the affected smoke tests.
5. **Q:** What is the safety net if an update breaks things? **A:** Roll back to the last good commit.

**In one line**
Every change goes round the same loop: test, push, rebuild, check.

---

## 13. 🔭 Basic CI with GitHub Actions

**What it is**
**Continuous Integration (CI)** automatically runs your checks every time code is pushed or a pull request is opened. **GitHub Actions** is GitHub's built-in automation that can do this. See the [main Deployment page](README.md#15-the-deployment-pipeline-cicd-safe-rollouts-and-rollback) for the full CI/CD picture.

**How it works**
Create `.github/workflows/tests.yml`:

```yaml
name: tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4          # check for the latest major version
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"           # match your project
      - run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest
      - run: pytest -q
```

Unit tests in CI should **not** call the real LLM. Replace the model call with a mock that returns a fixed answer. This keeps tests fast, free, repeatable and independent of anyone's API key. Real model calls belong in a separate integration or eval stage that uses a CI secret.

**Example**
A teammate changes the refund tool. CI runs, one test fails because the refund limit check was removed, and the change is blocked before it reaches users.

**Where it's used**
Almost every professional repository.

**Common mistake**
Putting a personal API key in the workflow file. Use the repo's Actions secrets if a real key is ever needed.

**Interview questions**
1. **Q:** What is CI? **A:** Automatically running checks on every push or pull request.
2. **Q:** Why mock the LLM in unit tests? **A:** Speed, cost, repeatability, no key needed.
3. **Q:** Where do keys for CI go? **A:** The repository's Actions secrets, never the YAML file.
4. **Q:** CI vs CD? **A:** CI checks changes; CD delivers or deploys validated changes.
5. **Q:** What should block a merge? **A:** Failing tests or failing eval thresholds.

**In one line**
CI is a robot that tests every change before users see it.

---

## 14. A live link is not production ready

**What it is**
A free-hosted demo proves the app can run online. Production means people can **depend** on it: securely, reliably and accountably.

**How it works**

| Demo on a free host | What production adds |
|---|---|
| Public link, anyone can use it | Login, roles and access control |
| Sample or synthetic data | Real data with privacy and legal review |
| Rules written for a demo | Validated business rules, human oversight |
| Session-only chat history | Durable database, audit trail |
| Read logs by hand | Monitoring, traces, alerts, cost tracking |
| Small shared resources | Scaling, uptime targets, rollback |

**Example**
An insurance claims demo gives "illustrative" deductible results. Before any real use it would need validated rules, security and privacy review, authentication, audit logs and a human approving decisions.

**Where it's used**
Interviews ("Is your project production ready?") and real project planning.

**Common mistake**
Calling a demo "production grade" on a resume. Say what it is: a deployed prototype, with its limits listed.

**Interview questions**
1. **Q:** Does a public URL mean production ready? **A:** No.
2. **Q:** Three things production adds? **A:** Authentication, monitoring, audit and governance (also scaling and validated logic).
3. **Q:** Why use synthetic data in demos? **A:** To avoid exposing real personal or financial data.
4. **Q:** How should you describe a demo honestly? **A:** As a deployed prototype with known limits.
5. **Q:** What comes after a working demo? **A:** Automated tests, observability, security and reliability work.

**In one line**
Live means reachable; production means dependable.

---

## 15. Cheat sheet

| Concept | Remember |
|---|---|
| Deployment | Make the app run where users can reach it |
| Laptop vs cloud | Cloud starts empty: only repo + settings + secrets |
| Project prep | Entry file, `requirements.txt`, `settings.py`, `.env.example`, `.gitignore`, tests |
| venv | One isolated package box per project |
| `requirements.txt` | The host installs only this; pin tested versions |
| Secrets | `.env` locally (ignored), platform secrets in cloud; leaked key = revoke first |
| `.gitignore` | Prevents leaks; does not remove already-committed files |
| Git | `add` selects · `commit` saves locally · `push` sends to GitHub |
| Visibility | Repo access and app access are separate; public demos spend your API credits |
| Streamlit Community Cloud | Repo + branch + `app.py` + Python version + Secrets → `.streamlit.app` link |
| Stages | Build (install) · startup (imports) · runtime (logic, model calls) |
| Smoke test | Short checklist of every main path, including a fresh visitor |
| Logs | Find the first real error; fix one cause; retest |
| Update loop | Edit · test · push · rebuild · check logs · smoke test |
| CI | Tests on every push; mock the LLM; keys only in Actions secrets |
| Honesty | A live demo is a deployed prototype, not production |

[← Back to Deployment](README.md) · [← All topics](../README.md)
