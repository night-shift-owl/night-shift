# Running Night Shift

## 1. Requirements

- Docker Desktop (or Docker Engine with Compose v2), git, and about 8 GB RAM.
- One model key for LiteLLM: an NVIDIA NIM key (free) and/or an OpenRouter key. Any OpenAI-compatible provider works.
- A GitHub token for the factory's bot account. The factory forks repos and pushes its work with it.

## 2. Install

```bash
git clone --recurse-submodules https://github.com/night-shift-owl/night-shift.git
cd night-shift/factory-app
bash scripts/setup.sh            # creates .env and fills in local passwords and secrets
```

Edit `.env` and set:

| Value | What it is |
|---|---|
| `NVIDIA_API_KEY` | model access |
| `GITHUB_PAT` | the bot's token |
| `HUB_DIR=../factory-hub` | where the hub is |
| `FACTORY_FLOOR_URL`, `FACTORY_FLOOR_TOKEN` | optional: the live dashboard to report to |

Then:

```bash
bash scripts/cloud-setup.sh      # starts every service and creates the agents, prompts, models and keys
bash scripts/prepull-images.sh   # pinned base images on this machine (fast starts)
bash scripts/warm-cache.sh       # the shared package cache (npm/pnpm/yarn/pip) for project containers
```

Open:

- **Paperclip** (the agents and the chat): http://localhost:3100
- **LiteLLM** (models and spend): http://localhost:4000/ui

## 3. Start a job

### A repo to work on

Create a task in Paperclip:

1. Click **New Task**.
2. Set the assignee to **orchestrator**.
3. Use the title `Fork this repo https://github.com/<owner>/<repo>`.

The factory then:

1. forks the repo into the bot account;
2. the architect writes the project notes;
3. devops runs the whole app locally and gives you the link, `http://localhost:3100/apps/<name>/`;
4. it asks "What would you like to change?".

### A change to a project that's already set up

Create a task:

1. Click **New Task**.
2. Set the assignee to **orchestrator**.
3. Use the title `In <project>: <the change>`.
4. Put details and acceptance criteria in the description.

The orchestrator recognises the project and goes straight to the change.

### Your part

Answer the factory's questions in the task's chat. It asks only when something is unclear or risky, and it never approves anything on your behalf.

## 4. Follow a job

| Where | What you see |
|---|---|
| **The task's chat** | Each agent's handoff and result, one comment per event. The orchestrator announces each step. |
| **Stages** | fork → understand → run → requirements → design → tests → build → verify → review → ship. The current stage is in `factory-hub/runs/<project>/stage.json` and in every Factory Floor heartbeat. |
| **Run trail** | `factory-hub/runs/<project>/`: the timeline (`log.md`), the plan, test results, `checks.json`, and full transcripts of every agent run (`transcripts/`). |
| **Project notes** | `factory-hub/work/<project>/PROJECT.md`, `decisions.md`, `progress.md`. |
| **Git** | One branch per change (`night-shift/<project>-cod-<n>`) in the project's fork and in the hub, paired commits, then a merge into `main` in both. |
| **Factory Floor** | `docker compose logs -f floor-reporter`. Every message and answer is in `factory-hub/runs/_floor/events.jsonl`. Reporting is on while `factory-hub/runs/_floor/ARMED` exists (`date +%s > factory-hub/runs/_floor/ARMED` to switch it on). |

## 5. How it checks its own work

- **Tests first.** The tester writes tests from the request before the builder starts.
- **A second check.** After the build, the tester verifies the change in a headless browser.
- **Review.** The reviewer reviews the diff.
- **The automated check.** `ns.py check` covers:
  - tests and regressions against the starting point;
  - secrets;
  - test integrity (no deleted or weakened tests);
  - phone and desktop screenshots, accessibility and speed;
  - the browser journeys.
  It must pass before the merge.
- **Problems that were already there** before the change are reported but never block it.
