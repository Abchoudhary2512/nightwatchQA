# NightwatchQA 🕵️‍♂️
### An autonomous QA crew that hunts flaky tests while you sleep

> Detect flaky tests. Gather evidence. Fix the cause with Tirion. Verify every change with reruns and SonarQube. Wake up to an honest report.

**🎥 Demo video:** [LINK] · **📊 SonarQube Cloud (this repo):** [LINK] · **📂 Overnight run log:** [`runs/RUN-XXX/`](runs/) · **🛠 How it was built:** [`docs/DEVELOPMENT_GUIDE.md`](docs/DEVELOPMENT_GUIDE.md)

Built for the **WeMakeDevs Night Shift** hackathon (Dec 17–23, 2026). **Built with Tirion, runs on Omega, gated by SonarQube.**

NightwatchQA is a team of AI agents for JavaScript and TypeScript test suites. Overnight it reruns a repository's tests, finds the ones that fail at random, works out why, asks Tirion for a small fix, checks that fix with reruns and the SonarQube quality gate, and opens a pull request only when every check passes. It never merges anything. A human does that in the morning.

---

## Contents

1. [The problem](#1-the-problem)
2. [What NightwatchQA does](#2-what-nightwatchqa-does)
3. [Quick start](#3-quick-start)
4. [Core features](#4-core-features)
5. [Architecture](#5-architecture)
6. [The agent team](#6-the-agent-team)
7. [Crash recovery](#7-crash-recovery)
8. [Run logs](#8-run-logs)
9. [How it was built: Tirion + SonarQube](#9-how-it-was-built-tirion--sonarqube)
10. [Project structure](#10-project-structure)
11. [Where NightwatchQA runs](#11-where-nightwatchqa-runs)
12. [Demo](#12-demo-3-minutes)
13. [Hackathon checklist](#13-hackathon-checklist)
14. [Limits and known gaps](#14-limits-and-known-gaps)

---

## 1. The problem

A flaky test passes sometimes and fails sometimes, with no code change in between. Flaky tests:

- waste developer time on failures that can't be reproduced,
- make CI unreliable, so "just rerun it" becomes the fix,
- teach teams to ignore red builds,
- hide real regressions among random failures.

Most tools stop at "this test failed". NightwatchQA goes further: **find it, explain it, fix it, prove the fix, and report back.**

## 2. What NightwatchQA does

Every night, the Omega crew:

1. Clones the target GitHub repository.
2. Reruns the test suite many times in shuffled order, spread across the night.
3. Finds tests that fail some of the time.
4. Collects logs, stack traces, test order and timing for every failure.
5. Measures what the failures have in common (test order, time, parallel workers, timeouts) and forms a hypothesis.
6. Hands the evidence to Tirion and asks for the smallest fix.
7. Reruns the fixed test and its related tests.
8. Runs SonarQube on the fix branch. If the quality gate fails, the issues go back to Tirion for another attempt.
9. Opens a pull request only when everything passes.
10. Writes a morning report built only from what the run saved.

If the process dies at 3 AM, Omega restores the run from its durable store and continues from the last finished step. Finished steps are not repeated, and no pull request is opened twice.

---

## 3. Quick start

### Prerequisites

- Node.js **22.18+** (runs the TypeScript sources directly)
- [Tirion](https://www.tirioncode.com/docs/) installed, with a model connected and SonarQube configured
- Omega CLI: `npm i -g @future-agi/omega && omega setup`
- A GitHub token that can push branches and open PRs on the target repository
- A SonarQube Cloud project for the target repository

> Only install Omega packages from the `@future-agi` scope. Never install anything from `@omega`.

### Setup

```bash
git clone https://github.com/[YOUR-USER]/nightwatchQA.git
cd nightwatchQA
npm install
cp .env.example .env   # fill in the values below
```

| Variable | Purpose |
|---|---|
| `MODEL_API_KEY` | Model provider key for the Omega agents |
| `GITHUB_TOKEN` | Clone the target repo, push fix branches, open PRs |
| `TARGET_REPO` | `owner/repository` to hunt flakes in |
| `TARGET_TEST_COMMAND` | Optional override, e.g. `npx vitest run` (auto-detected otherwise) |
| `SONAR_HOST_URL` | `https://sonarcloud.io` |
| `SONAR_TOKEN` | Run analysis and read results from SonarQube Cloud |
| `SONAR_ORGANIZATION` | Your SonarQube Cloud organization key |
| `SONAR_PROJECT_KEY` | SonarQube project of the **target** repository |
| `RERUNS` | Suite reruns per night (default `300`) |
| `NIGHT_WINDOW_HOURS` | Spread reruns across this many hours (default `7`) |
| `VERIFY_RERUNS` | Reruns a fix must pass (default `50`) |
| `MAX_FIX_ATTEMPTS` | Tirion attempts per test before giving up (default `3`) |
| `SLACK_WEBHOOK_URL` | Optional: where the morning report is posted |

### Run

```bash
npm run night        # start an overnight run (unattended)
npm run resume       # resume the latest interrupted run
npm run chaos        # kill the process at a random step, restart, check recovery
npm run report       # rebuild the morning report from a run's saved evidence
npm test             # NightwatchQA's own test suite
```

---

## 4. Core features

### A. Flake detection

Repeated, shuffled runs of the suite. Supported to start with: **Jest** and **Vitest**, JavaScript and TypeScript.

For every test NightwatchQA records:

| Metric | Description |
|---|---|
| Executions | How many times the test ran |
| Passed / failed | Outcome counts |
| Flake rate | Failed ÷ executions |
| Failure signatures | Distinct error messages and top stack frames |
| Duration | Time per run, and how close it came to the timeout |
| Context | Which tests ran before it, worker count, time of day |

```text
Test: users.spec › creates a user
Executions: 100 · Passed: 87 · Failed: 13
Flake rate: 13% · Status: FLAKY
```

Each test is classified as **flaky**, **always failing** (a real bug, not a flake), **stable**, or **not enough evidence**.

Reruns are spread across the night on purpose. Some flakes depend on the clock (midnight, date boundaries, time zones), and a suite rerun 300 times in a row would never see them.

### B. Root cause analysis

The Root Cause Analyst works in two stages.

**1. Evidence (computed, not guessed).** From the saved run history it measures:

| Signal | How it's measured | What it suggests |
|---|---|---|
| Order dependence | Failure rate when test X ran earlier in the same file or worker vs. when it didn't | Shared state, missing cleanup |
| Parallelism | Failure rate by worker count | Shared files, ports, databases |
| Timing | Duration vs. timeout; failures clustered near the limit | Slow async work, races |
| Clock | Failures by hour or date | Date and time-zone bugs |
| Signature | One error message vs. many | One cause vs. several |

**2. Hypothesis (model-generated, labelled as such).** An LLM reads the evidence, the failing test and the code under test, and proposes a cause with a confidence score and a suggested fix.

**Evidence and hypotheses are kept separate in every report.** A model's explanation is never presented as a confirmed root cause.

### C. Fix engineer

1. Creates an isolated branch with a predictable name, e.g. `nightwatchqa/<test-hash>`.
2. Calls Tirion headlessly (`tirion --prompt`) inside a git worktree, with the test, the evidence and the hypothesis.
3. Asks for the smallest change that fixes the cause, with no unrelated refactoring.
4. Captures the diff and hands it to the Verification Agent.

### D. Verification

One green run proves nothing for a flaky test. The Verification Agent:

- applies the safety rules to the diff (below),
- reruns the fixed test (default **50 times**, shuffled, with parallel workers),
- runs the related test files,
- checks the results against the original failure signatures,
- **runs SonarQube analysis on the fix branch, then reads the quality gate and new issues through the SonarQube Web API.** If the gate fails, the issues go back to Tirion for another attempt, up to `MAX_FIX_ATTEMPTS`.

**A pull request opens only when all of these hold:**

- ✅ The test passes every required rerun.
- ✅ Related tests pass.
- ✅ The SonarQube quality gate passes on the fix branch.
- ✅ The diff passes the safety rules.

### E. Safety rules

| Rule | Why |
|---|---|
| **No lazy fixes.** Diffs that only add retries, sleeps or longer timeouts are rejected. | They hide the flake instead of fixing it. |
| **No skipping or deleting tests.** `.skip`, `.only`, `xit` or removed assertions are rejected. | Silencing a test is not a fix. |
| **Stay in scope.** Diffs that touch files unrelated to the test and its subject are rejected. | Keeps fixes reviewable. |
| **Humans decide risky fixes.** Confidence below 0.7 or diffs over 40 lines are held as "Needs you". | Big or uncertain changes deserve a person. |
| **Never auto-merge.** | The team stays in control of `main`. |
| **Bounded retries.** After `MAX_FIX_ATTEMPTS` the test is marked "gave up" with its evidence. | No infinite loops at 3 AM. |
| **No secrets in logs.** Tokens and env values are redacted before anything is written to `runs/`. | Run logs are committed to the repo. |

### F. Morning report

Built **only from the run's saved events**, never from model memory. Every run ends with:

- tests analysed, flaky tests found, always-failing tests,
- **Fixed and verified**: PR links, rerun results, SonarQube result,
- **Needs you**: held fixes and why (low confidence, diff too big),
- **Gave up**: with the evidence collected,
- **What went wrong**: crashes and recoveries, failed quality gates, Tirion retries, errors,
- total run time and cost per fix attempt where available.

It is written to `runs/RUN-XXX/morning-report.md` and, if configured, posted to Slack. A report that admits what failed is more useful than one that only shows wins.

---

## 5. Architecture

```mermaid
flowchart TD
    A[Target GitHub repo] --> C[Omega crew]

    C --> D[Test Runner]
    D --> E[Flake Detector]
    E --> F[Root Cause Analyst]
    F -->|confidence ≥ 0.7| G[Fix Engineer]
    F -->|confidence < 0.7| P[Needs you]

    G --> J[Tirion: tirion --prompt]
    J --> K[Fix branch]

    K --> H[Verification Agent]
    H --> S{Safety rules}
    S -->|fail| G
    S -->|pass| L[Reruns + related tests]
    L --> M[SonarQube scan + Web API]
    M --> N{All checks pass?}

    N -->|yes| O[Open PR, never merge]
    N -->|gate failed, attempts left| G
    N -->|attempts used up| P

    C --> Q[(Omega durable store)]
    C --> R[(runs/ JSONL logs)]
    C --> HX[(SQLite test history)]

    O --> RP[Report Agent]
    P --> RP
    R --> RP
```

### Technology

| Layer | Technology | Job |
|---|---|---|
| Agent team | **Omega** (`@future-agi/omega-core`, `omega-sdk`, `omega-memory`) | Agents, handoffs, scheduling |
| Durable execution | **Omega durable runs** (cookbook 39) | One checkpoint per step, resume after a crash |
| Nightly schedule | **Omega scheduled agent** (cookbook 41) | Starts the run each night |
| Coding agent | **Tirion** (`tirion --prompt`, cookbook 52 pattern) | Every code change |
| Code quality | **SonarQube Cloud** | Gate on every fix, and on this repo's own `main` |
| Language | TypeScript on Node.js 22.18+ | Agents and integrations |
| Source control | GitHub REST API | Branches, PRs |
| Test frameworks | Jest, Vitest | Repeated runs with JSON reporters |
| Test history | SQLite (`node:sqlite`) | Pass/fail history across nights |
| Schemas | zod | Validated handoffs between agents |
| Audit trail | JSONL in `runs/` | Append-only, timestamped |

> **Checkpoints live in Omega's durable store. SQLite only holds test history.** Two jobs, two stores.

### One night, step by step

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer
    participant O as Omega crew
    participant DS as Durable store
    participant GH as GitHub
    participant TR as Test Runner
    participant RC as Root Cause Analyst
    participant FE as Fix Engineer
    participant TI as Tirion
    participant VA as Verification Agent
    participant SQ as SonarQube Cloud
    participant RP as Report Agent

    Dev->>O: npm run night, then sleeps
    O->>DS: Create RUN-001
    O->>GH: Clone target repo
    O->>DS: Checkpoint: repo ready, tests found

    loop Rerun 1..300, shuffled, spread over the night
        O->>TR: Run suite
        TR-->>O: Per-test results, logs, order, timing
        O->>DS: Checkpoint: rerun N done
    end

    Note over O,DS: 03:12 process killed during rerun 148
    O->>DS: Restart, load RUN-001
    DS-->>O: 147 reruns done, 0 PRs
    O->>O: Log recovery, resume at rerun 148

    O->>O: Flake Detector classifies tests
    O->>DS: Checkpoint: classification

    loop Each flaky test
        O->>RC: Evidence + hypothesis
        RC-->>O: Cause, confidence
        O->>DS: Checkpoint: investigation
        alt Confidence < 0.7
            O->>DS: Needs you
        else Confident
            FE->>TI: tirion --prompt (test, evidence, hypothesis)
            TI-->>FE: Diff
            FE->>GH: Push to nightwatchqa/<hash>
            O->>DS: Checkpoint: fix attempt 1
            VA->>VA: Safety rules, 50 reruns, related tests
            VA->>SQ: Scan branch, read gate + new issues
            SQ-->>VA: Gate FAILED (1 new issue)
            VA-->>FE: Issues
            FE->>TI: tirion --prompt (fix SonarQube issue)
            FE->>GH: Push
            O->>DS: Checkpoint: fix attempt 2
            VA->>SQ: Scan again
            SQ-->>VA: Gate PASSED
            O->>DS: PR already recorded for this branch?
            O->>GH: PR already open for this branch?
            O->>GH: Open PR (never merged)
            O->>DS: Record PR
        end
    end

    O->>RP: Build report from saved events
    RP-->>O: morning-report.md (+ Slack)
    O->>DS: Checkpoint: run complete
    Dev->>RP: 07:00 reads report, reviews PRs
```

### Example night

> **Illustrative scenario.** The repo, tests and numbers below show how a typical night plays out. Real runs are in [`runs/`](runs/).

A team maintains `acme/checkout-service`, a TypeScript API with 1,240 Jest tests. About one CI build in five fails, and rerunning usually "fixes" it. Priya, the tech lead, points NightwatchQA at the repo and goes home.

| Time | Who | What happens | Evidence |
|---|---|---|---|
| 23:00 | Priya | Runs `npm run night`, logs off. | `RUN-014` created |
| 23:00 | Omega crew | Clones `main`, finds 1,240 tests. | `run_started`, `tests_discovered` |
| 23:02–03:12 | Test Runner | Shuffled reruns, one checkpoint each. | 147 `rerun_completed` |
| 03:12 | *(crash)* | Process killed during rerun 148. | Last checkpoint: rerun 147 |
| 03:13 | Durable store + crew | Restart, load `RUN-014`, resume at rerun 148. | `recovery-events.jsonl`: resumed at 148, 0 repeated |
| 03:13–04:40 | Test Runner | Reruns 148–300. | 153 more `rerun_completed` |
| 04:41 | Flake Detector | 6 flaky, 1 always failing, the rest stable. | `test-results.json` |
| 04:43 | Root Cause Analyst | `orders.spec › sorts by date` failed 28/300. **Evidence:** it failed in 27 of 31 runs where `cart.spec` ran first in the same worker, and in 1 of 269 otherwise. **Hypothesis:** leftover rows in a shared test database, and the query has no `ORDER BY`. Confidence 0.86. | `root-cause-report.json` |
| 04:45 | Fix Engineer + Tirion | 12-line fix: a fresh database per test and an explicit `orderBy`. | Commit 1 on `nightwatchqa/3fa2c1` |
| 04:48 | Verification Agent | Safety rules pass. 50/50 reruns and the `orders` tests pass. | `verification.json` |
| 04:50 | SonarQube | Gate **fails**: 1 new issue (unused variable). | Gate result |
| 04:51 | Tirion | Removes the variable. | Commit 2 |
| 04:53 | SonarQube | Gate **passes**. | Gate result |
| 04:54 | Omega crew | No PR recorded or open for this branch. Opens **PR #414**. | `pr_opened` |
| 04:55–06:40 | Whole crew | Other 5 flaky tests: 2 fixed (PRs #412, #413), 1 held (confidence 0.62), 1 held (Tirion's diff was 120 lines), 1 gave up with evidence. | Per-test events |
| 06:55 | Report Agent | Report from saved events, posted to Slack. | `morning-report.md` |
| 07:00–07:10 | Priya | Merges 3 PRs, files a bug for the always-failing test, assigns the 2 held tests. | Merged PRs |

Three flakes fixed with proof, three explained, one real bug surfaced, one crash survived with nothing repeated, and ten minutes of Priya's morning spent.

### Who does what

| Actor | Does | Never does |
|---|---|---|
| Developer | Starts runs, reviews and merges PRs, decides held tests | Watches the run |
| Omega crew | Order of work, handoffs, retries, PR vs. hold, duplicate checks | Writes code |
| Omega durable store | Saves every step, restores after a crash | Decides what's next |
| Test Runner | Runs suites, records raw results | Judges flakiness |
| Flake Detector | Classifies tests from history | Investigates causes |
| Root Cause Analyst | Evidence + labelled hypothesis + confidence | Changes code |
| Fix Engineer | Branches, briefs Tirion, pushes commits | Writes the fix itself |
| Tirion | Every code change, small and targeted | Decides if a fix is good enough |
| Verification Agent | Safety rules, reruns, SonarQube | Fixes code |
| SonarQube Cloud | Quality gate and issues | Runs tests |
| GitHub | Branches, commits, PRs | Merges anything automatically |
| Report Agent | The morning report, from saved events | Claims the log can't back up |

---

## 6. The agent team

| Agent | Job | Output (zod-validated) |
|---|---|---|
| Test Runner | Shuffled suite reruns | `{rerun, seed, workers, results[]}` |
| Flake Detector | Classify tests from history | `{testId, runs, fails, flakeRate, classification}` |
| Root Cause Analyst | Evidence, then hypothesis | `{testId, evidence[], hypothesis, confidence, suggestedFix}` |
| Fix Engineer | Brief Tirion, push the branch | `{testId, branch, attempt, diff, commitSha}` |
| Verification Agent | Safety, reruns, SonarQube | `{verdict, reruns, passed, gate, newIssues[], reason}` |
| Report Agent | Morning report | `morning-report.md` (+ Slack message) |

Agents hand work to each other through **validated, structured results**, not free-form chat. Omega owns the order of work, the saved state, retries and recovery.

---

## 7. Crash recovery

### One checkpoint per unit of work

1. Clone and test discovery
2. **Each suite rerun** (a kill at rerun 147 resumes at 148)
3. Classification
4. Each investigation
5. Each Tirion fix attempt
6. Each verification
7. Each pull request
8. The morning report

```text
RUN-001
[DONE]        Repository cloned
[DONE]        Tests discovered
[DONE]        147/300 reruns
[IN PROGRESS] Rerun 148
[PENDING]     Investigations
[PENDING]     Tirion fixes
[PENDING]     Verification + SonarQube
[PENDING]     Pull requests
```

### No repeated side effects

A checkpoint alone doesn't stop external actions repeating. A crash can land after GitHub creates a PR but before NightwatchQA saves its number. So:

- every step has a stable task ID (e.g. `fix:<test-hash>:attempt-2`),
- branch names are derived from the test, so a retry finds the same branch,
- commits carry a `NightwatchQA-Task: <task-id>` trailer, so a resumed step can see it already pushed,
- before opening a PR, NightwatchQA checks its store **and** asks GitHub for an open PR from that branch,
- an interrupted step's outcome is checked before it is retried.

### Pull-the-plug test

```bash
npm run chaos
```

1. Starts a run and waits until it has saved some checkpoints.
2. Kills it with `SIGKILL` at a random step.
3. Restarts it. Omega restores the same run ID.
4. Checks that finished steps were not repeated and that in-flight steps were reconciled.
5. Lets the run finish and write its report.

**Pass criteria:** same run ID · no step ID finished twice · no duplicate `pr_opened` · a `resumed` event in `runs/RUN-XXX/recovery-events.jsonl`.

---

## 8. Run logs

Every run leaves its full history in the repo:

```text
runs/
└── RUN-001/
    ├── execution.jsonl        # every step, start and finish
    ├── agent-events.jsonl     # agent handoffs and decisions
    ├── recovery-events.jsonl  # crashes and resumes
    ├── test-results.json      # per-test stats and classification
    ├── root-cause-report.json # evidence and hypotheses
    ├── verification.json      # reruns, safety, SonarQube per fix
    └── morning-report.md
```

```json
{
  "ts": "2026-12-21T02:30:00.000Z",
  "runId": "RUN-001",
  "agent": "flake-detector",
  "taskId": "classify",
  "event": "flaky_test_detected",
  "status": "completed",
  "data": { "testId": "users.spec › creates a user", "flakeRate": 0.13 }
}
```

Logs are append-only and redacted. Omega traces can also be exported over OpenTelemetry.

---

## 9. How it was built: Tirion + SonarQube

NightwatchQA was built with **Tirion**, with **SonarQube Cloud** connected from the first commit. The full step-by-step build, with the Tirion prompts used, is in [`docs/DEVELOPMENT_GUIDE.md`](docs/DEVELOPMENT_GUIDE.md).

- Planned and built in Tirion, committed in small steps.
- A GitHub Action runs tests with coverage and SonarQube on every push and PR.
- Tirion fixed what SonarQube found. The quality gate passes on `main` on the real code.

**SonarQube issues found and fixed during the build:**

| Commit | SonarQube issue | Fixed by |
|---|---|---|
| [`abc123`](#) | [RULE ID]: [description] | Tirion |
| [`def456`](#) | [RULE ID]: [description] | Tirion |
| [`ghi789`](#) | [RULE ID]: [description] | Tirion |

> Replace these rows with real examples from the SonarQube project history.

There are two SonarQube projects, with two jobs:

| Project | Repo | Job |
|---|---|---|
| NightwatchQA | this repo | Proves NightwatchQA's own code holds up (qualification) |
| Target | the repo being fixed | Gates every fix NightwatchQA proposes |

---

## 10. Project structure

```text
nightwatchQA/
├── src/
│   ├── cli.ts                    # night | resume | report entry points
│   ├── config.ts                 # env loading and validation
│   ├── crew/
│   │   ├── workflow.ts           # the night's steps, in order
│   │   ├── durable.ts            # thin adapter over Omega durable runs
│   │   └── schedule.ts           # nightly trigger (cookbook 41)
│   ├── agents/
│   │   ├── test-runner.ts
│   │   ├── flake-detector.ts
│   │   ├── root-cause.ts
│   │   ├── fix-engineer.ts
│   │   ├── verifier.ts
│   │   └── reporter.ts
│   ├── integrations/
│   │   ├── github.ts
│   │   ├── tirion.ts             # headless tirion --prompt wrapper
│   │   ├── sonarqube.ts          # scan + Web API: gate and issues
│   │   └── frameworks/           # jest.ts, vitest.ts
│   ├── history/db.ts             # node:sqlite test history
│   ├── safety/rules.ts           # diff checks
│   ├── log/events.ts             # JSONL writer with redaction
│   └── shared/schemas.ts         # zod schemas for every handoff
├── test/                         # NightwatchQA's own tests (Vitest)
├── scripts/chaos.ts              # pull-the-plug test
├── examples/flaky-demo-repository/  # seeded flakes for the demo
├── runs/                         # committed run evidence
├── docs/DEVELOPMENT_GUIDE.md
├── .github/workflows/sonar.yml
├── sonar-project.properties
├── .env.example
├── package.json
└── tsconfig.json
```

---

## 11. Where NightwatchQA runs

| Target | Purpose |
|---|---|
| **[FORK OF A REAL OPEN-SOURCE REPO]** | The real 6+ hour overnight run, on flaky tests reported in real issues. PRs link to those issues. |
| `examples/flaky-demo-repository` | A small repo with known flakes, used **only** to keep the demo video short and easy to follow. |

The overnight run and its logs are real. Simulated logs are never used as qualification evidence.

---

## 12. Demo (3 minutes)

| Time | What you see |
|---|---|
| 0:00–0:20 | The problem: a test that fails one run in eight. |
| 0:20–0:50 | Tirion building NightwatchQA; a SonarQube issue found and fixed. |
| 0:50–1:20 | The Omega crew: reruns, detection, evidence vs. hypothesis. |
| 1:20–1:50 | Tirion's fix **fails** the quality gate, gets fixed, passes 50/50 reruns. |
| 1:50–2:25 | **Pull the plug:** `SIGKILL` mid-run → restart → resumes at the next step, no duplicate PR. |
| 2:25–3:00 | The PR, the 6-hour run log, the morning report. |

---

## 13. Hackathon checklist

| Requirement | Status |
|---|---|
| Public repo created during the hackathon | ⬜ |
| Built with Tirion | ⬜ |
| SonarQube quality gate passing on `main` | ⬜ |
| Agents run on Omega | ⬜ |
| Unattended run ≥ 6 hours, log in `runs/` | ⬜ |
| Pull-the-plug test passes | ⬜ |
| Omega agents read SonarQube results and act on them | ⬜ |
| Every code change goes through Tirion | ⬜ |
| PRs only after all checks pass, never auto-merged | ⬜ |
| No duplicate external actions after restart | ⬜ |
| Morning report | ⬜ |
| Demo video ≤ 3 minutes | ⬜ |
| Feedback form submitted | ⬜ |
| X and LinkedIn posts (optional, social prize) | ⬜ |

---

## 14. Limits and known gaps

- Jest and Vitest only. Mocha, Playwright and others are not supported yet.
- Root cause hypotheses are model-generated and can be wrong. That's why they're labelled, scored and verified.
- Some flakes need infrastructure NightwatchQA can't reproduce on one machine (real networks, other services). Those end up as "Needs you" or "Gave up" with evidence.
- 50 clean reruns make a fix very likely, not certain. A test that failed 1 run in 300 needs far more reruns to prove anything, so very rare flakes are held for a human instead of fixed.

---

**Find the flake. Fix the cause. Prove the fix. Sleep better.**
