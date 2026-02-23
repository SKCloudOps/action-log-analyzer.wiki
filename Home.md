# Action Log Analyzer

**CI intelligence for every run — timing, test results, root cause analysis, and full build context.**

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/6e30e673-4be1-4dea-8d2c-dafc547a0632" />


Action Log Analyzer runs on **every workflow run** — whether jobs pass or fail. It posts a clear, actionable summary to your PR or Job Summary.

---

## How It Helps You

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/7893e949-3700-4305-b0c2-6a4e730d48d7" />

| Step | What Happens |
|:-----|:-------------|
| **1. Your Code Runs** | Your CI pipeline runs (build, test, deploy) |
| **2. We Collect Information** | We gather job results, logs, and timing |
| **3. Smart Analysis** | We find root cause, slow steps, test results, and warnings |
| **4. You Get Clear Feedback** | Summary appears in your PR or job results with next steps |

**Before:** Confusing logs  
**After:** Clear summary with what went wrong and how to fix it

---

## When Jobs Fail

- Root cause analysis
- Suggested fixes
- Error context
- Step timeline with slow step detection
- Test results, annotations, warnings
- Build parameters, cloned repos, artifact URLs

## When Jobs Pass

- Job durations with queue time
- Test results, annotations
- Step timeline with slow step flags
- Warnings, build parameters
- Actions & Docker images used, artifact URLs

## Always

- Retry awareness
- Workflow context (trigger event, workflow name, run number)

---

**No external API keys. No extra cost. Just add one job to your workflow.**

- [Architecture](Architecture) — Technical architecture and diagrams
- [Quick Start](../README.md#quick-start) — Add to your workflow
