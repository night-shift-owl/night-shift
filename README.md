# Night Shift 🦉

An AI software factory: give it a repository and a change (or a problem statement), and a team of agents takes it to a running,
tested, merged result, reporting every minute to a live dashboard.

This is the umbrella repo. It holds the two parts of the factory as linked folders:

| Folder | What it is |
|---|---|
| [`factory-app/`](https://github.com/night-shift-owl/factory-app) | The services that run the factory: Paperclip (agents and chat), LiteLLM (the only way to a model), Postgres, Caddy, the stack runner (runs each project in its own Docker Compose stack), the browser-checks service, a headless browser (Playwright MCP), the status and Factory Floor reporters, and the agents' prompts and tool rights. |
| [`factory-hub/`](https://github.com/night-shift-owl/factory-hub) | The agents' workspace: each project as a git submodule (`projects/`), project notes (`work/`), the run trail and transcripts (`runs/`), rules and standards, and the scripts agents use (`scripts/`). |

## The team

| Agent | Does |
|---|---|
| orchestrator | sizes the request, asks only what matters, hands the task from agent to agent in one chat |
| architect | reads the code, writes the project notes |
| devops | runs the whole app locally |
| tester | writes browser and API tests from the request, verifies |
| builder | implements on a task branch |
| reviewer | reviews the diff |
| product manager | requirements for large changes |
| UX designer | screens for large changes |

All of them run on free or open-weight models through LiteLLM: NVIDIA NIM, with OpenRouter as the fallback.

Every change gets one branch in the project's fork and in the hub. Each commit is a pair (code in the fork, trail in the hub). After review and the automated check, the change is merged into `main` in both.

## Start

```bash
git clone --recurse-submodules https://github.com/night-shift-owl/night-shift.git
cd night-shift
```

Then follow [INSTRUCTION.md](INSTRUCTION.md).

## Licence

MIT, see [LICENSE](LICENSE).
