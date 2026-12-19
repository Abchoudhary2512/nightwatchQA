<div align="center">

# 🌙 NightwatchQA

**An AI agent crew that finds and fixes flaky tests while you sleep.**

[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=Abchoudhary2512_nightwatchQA&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Abchoudhary2512_nightwatchQA)
![Built with Tirion](https://img.shields.io/badge/built%20with-Tirion-blue)
![Runs on Omega](https://img.shields.io/badge/runs%20on-Omega-purple)
![Node 22.18+](https://img.shields.io/badge/node-22.18%2B-green)



*Built for the WeMakeDevs **Night Shift** hackathon.*

</div>

---

## What it does

Flaky tests pass sometimes and fail sometimes with no code change. They make CI noisy and teach teams to ignore red builds.

Every night, NightwatchQA:

1. **Reruns** your Jest or Vitest suite hundreds of times, shuffled and spread across the night.
2. **Detects** tests that fail at random, and separates them from real bugs.
3. **Investigates** each one: measured evidence (test order, workers, timing) plus a clearly labelled AI hypothesis.
4. **Fixes** it by handing the evidence to **Tirion**.
5. **Verifies** the fix: 50 clean reruns, related tests, and the **SonarQube** quality gate. A failed gate goes back to Tirion.
6. **Opens a PR** only when every check passes. It never merges.
7. **Reports** what happened in a morning report built only from the run's saved logs.

If the process crashes at 3 AM, **Omega** resumes from the last finished step. Nothing is repeated, and no PR is opened twice.

## How it works

```mermaid
flowchart LR
    A[Test Runner] --> B[Flake Detector]
    B --> C[Root Cause Analyst]
    C -->|confident| D[Fix Engineer]
    C -->|unsure| H[Needs you]
    D --> T[Tirion]
    T --> E[Verification Agent]
    E -->|reruns + SonarQube pass| P[Open PR]
    E -->|gate failed| D
    E -->|retries used up| H
    P --> R[Morning report]
    H --> R
```

| Agent | Job |
|---|---|
| **Test Runner** | Runs the suite in shuffled order, records every result |
| **Flake Detector** | Classifies each test: flaky, always failing, stable, not enough data |
| **Root Cause Analyst** | Computes evidence, then asks a model for a hypothesis with a confidence score |
| **Fix Engineer** | Briefs Tirion (`tirion --prompt`) on an isolated branch |
| **Verification Agent** | Safety rules, reruns, related tests, SonarQube gate |
| **Report Agent** | Writes the morning report from saved events only |

Agents hand off through schema-validated results. Omega runs the crew and saves a checkpoint after every step.

## Quick start

Requires Node.js 22.18+, [Tirion](https://www.tirioncode.com/docs/) and the Omega CLI (`npm i -g @future-agi/omega && omega setup`).

```bash
git clone https://github.com/Abchoudhary2512/nightwatchQA.git
cd nightwatchQA
npm install
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `MODEL_API_KEY` | Model provider key for the agents |
| `GITHUB_TOKEN` | Push fix branches and open PRs |
| `TARGET_REPO` | `owner/repo` to hunt flakes in |
| `SONAR_TOKEN`, `SONAR_ORGANIZATION`, `SONAR_PROJECT_KEY` | SonarQube Cloud project of the target repo |
| `RERUNS` / `NIGHT_WINDOW_HOURS` | Suite reruns per night (300) spread over N hours (7) |
| `VERIFY_RERUNS` / `MAX_FIX_ATTEMPTS` | Reruns a fix must pass (50) / Tirion attempts per test (3) |
| `SLACK_WEBHOOK_URL` | Optional: post the morning report |

```bash
npm run night    # start an overnight run
npm run resume   # continue an interrupted run
npm run chaos    # pull-the-plug test: kill mid-run, restart, check recovery
npm run report   # rebuild the morning report from saved logs
```

## Safety rules

- **No lazy fixes:** diffs that only add retries, sleeps or longer timeouts are rejected.
- **No silencing:** `.skip`, `.only` or removed assertions are rejected.
- **Stay in scope:** changes to unrelated files are rejected.
- **Humans decide risky fixes:** confidence below 0.7 or diffs over 40 lines are held as *Needs you*.
- **Never auto-merge**, bounded retries, and secrets are redacted from logs.

## Crash recovery

Each unit of work (every rerun, investigation, fix attempt, verification and PR) is its own durable Omega step. After a crash the same run resumes at the next unfinished step.

External actions are made safe to repeat: branch names come from the test, commits carry a `NightwatchQA-Task` trailer, and before opening a PR the crew checks both its store and GitHub.

`npm run chaos` proves it: it kills the process with `SIGKILL`, restarts it, and checks that no step ran twice and no PR was duplicated.

## Run logs

Every run leaves its evidence in the repo:

```text
runs/RUN-001/
├── execution.jsonl         # every step, timestamped
├── agent-events.jsonl      # handoffs and decisions
├── recovery-events.jsonl   # crashes and resumes
├── test-results.json       # per-test stats
├── root-cause-report.json  # evidence and hypotheses
├── verification.json       # reruns + SonarQube per fix
└── morning-report.md
```

## Built with Tirion + SonarQube

Every line of NightwatchQA was written with Tirion. A GitHub Action runs the tests, coverage and SonarQube on every push, and Tirion fixed what SonarQube found. 

| Commit | SonarQube issue | Fixed by |
|---|---|---|
| [`abc123`](#) | [RULE]: [description] | Tirion |
| [`def456`](#) | [RULE]: [description] | Tirion |

## Limits

- Jest and Vitest only.
- Hypotheses come from a model and can be wrong. That's why they're labelled, scored and verified.
- Flakes that need real networks or other services usually end up as *Needs you*.
- 50 clean reruns make a fix very likely, not certain. Very rare flakes are held for a human.

---

<div align="center">

**Find the flake. Fix the cause. Prove the fix. Sleep better.**

</div>
