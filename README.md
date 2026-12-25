<div align="center">

# 🙋 Dibs

### Your AI teammates call dibs on the right work for your juniors.

**The AI does the work. Your juniors still get the reps.**

[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](go.mod)
[![Built on Switch](https://img.shields.io/badge/built%20on-Switch-7c6cf0)](https://github.com/sandbox-quantum/switch)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<img src="docs/assets/dashboard.png" alt="Dibs ramp dashboard: hint depth falling from L2.0 to L0.7, independence up 75 points, 385 senior minutes saved, and an evidence-based skill map" width="860">

</div>

```bash
go run ./cmd/dibs demo   # the whole story in 10 seconds, no setup
```

> 🏆 **SLAY HACKS 2026 submission** · Track: Education · Intelligent agents · Responsible AI
> Full Devpost write-up: [docs/SUBMISSION.md](docs/SUBMISSION.md)

### Submission at a glance

| SLAY HACKS requirement | Where to find it |
|---|---|
| 1. Project name and overview | **Dibs**: AI agents that hold back the right tickets so junior engineers still learn. [Overview](#what-dibs-does) |
| 2. Problem and solution | [The problem](#the-problem) · [What Dibs does](#what-dibs-does) |
| 3. AI implementation | [How AI is used](#how-ai-is-used) · [How it works](#how-it-works) |
| 4. Working demo | `go run ./cmd/dibs demo` (no accounts, ~10 s), which writes `dibs-demo/dashboard.html`. Real-repo demo: [`examples/demo-shop`](examples/demo-shop) |
| 5. Screenshots | [Dashboard](docs/assets/dashboard.png) · [Architecture](docs/architecture.svg) · [Live transcript](#see-it-work) |
| 6. Source code and setup | This repository · [Quick start](#quick-start) · [Setup guide](docs/setup.md) |
| 7. Demo video | See the link in the Devpost submission |

### How Dibs meets the judging criteria

| Criterion | What Dibs brings |
|---|---|
| **Innovation and creativity** | Agent tools ask how people hand work *to* agents. Dibs asks which work agents should hand *back*, so the team still has senior engineers in five years. |
| **Technical execution** | A deterministic Go ledger on SQLite WAL, a hint checker enforced in code, a GitHub Action that blocks PRs, and an autopilot. The demo runs the real engine end to end. Tests cover the rules with unit, property, fuzz and multi-process stress tests. |
| **Real-world impact** | Entry-level work is exactly what agents now finish in 20 minutes. Dibs keeps those reps for juniors while delivery continues, and it measures the gain: hint depth, independence and senior minutes saved. |
| **AI integration and responsible use** | Claude Code and Codex run as teammates under one shared rule. **The model proposes and the ledger decides**: every decision is explainable (`@dibs why 3`), every hint is checked by code, and a human approves every reservation. |
| **Design and UX** | It works in the chat apps teams already use: one tap to approve, a dashboard that needs no JavaScript, and a 10-second demo with no setup. |

---

## The problem

Every team now has agents that can close an entry-level ticket in 20 minutes. So the junior never gets the 3-hour version, and that 3-hour version is how juniors become seniors.

- Employment for 22–25-year-olds in the most AI-exposed jobs, software development among them, fell **13%** relative to older workers (Stanford Digital Economy Lab, *Canaries in the Coal Mine*, 2025).
- AWS CEO Matt Garman called replacing juniors with AI *"the dumbest thing I've ever heard"*, because it breaks the pipeline that produces senior engineers.
- Mentoring still runs on senior time, the scarcest resource on the team. Most of it goes on first-pass guidance, not the moments that need a senior.

Every agent workflow today asks *how do humans hand work to agents?* Dibs asks the opposite: **which work should the agents hand back, so the team still has seniors in five years?**

## What Dibs does

Dibs is a Switch room for a software team. It runs Claude Code and Codex as teammates, a deterministic ledger that makes every decision, and a GitHub Action that enforces those decisions.

| | |
|---|---|
| 🙋 **Calls dibs on learning tickets** | Each new issue is scored against the junior's evidence-based skill map. Dibs picks the ticket just past what they can do: low blast radius, real deadline slack. The senior approves with one tap. Everything else goes to the builder agent. |
| 🪜 **Coaches without solving** | One room rule binds Claude Code *and* Codex: on a reserved ticket they give graded hints (L1 nudge → L4 analogy), never the answer. Deeper hints unlock only after honest attempts, and **code checks every hint before it is posted.** |
| 🛡️ **Enforces it on GitHub** | `dibs-guard` blocks any PR that closes a reserved ticket unless the junior wrote it. The rule holds even when someone tells an agent to "just fix it". |
| 🎓 **Spends senior time where it counts** | Codex runs a Socratic first-pass review. The senior is pinged only for flagged *teaching moments* (≈5 min each) and the final sign-off. |
| 📈 **Proves growth with evidence** | Every merged rep moves the skill map: Unseen → Exposed → Guided → Independent → Fluent. The map is a Switch room document only `dibs` can write. A weekly ramp report and dashboard track hint depth, independence and senior minutes saved. |
| ⏱️ **Never stalls delivery** | A learning budget caps reps per junior and share of backlog. If a deadline moves, Dibs releases the ticket to the builder, who finishes from the junior's branch and credits them. The junior gets a walkthrough. |
| 🤖 **Runs itself** | `dibs autopilot` polls GitHub, triages, scores, applies deadlines and posts into the Switch rooms on its own. The weekly report arrives every Monday. |

## See it work

These are real messages from `dibs demo`, which plays a team's week through the actual engine:

```text
#payments-team
🙋 DIBS for @asha → #3 POST /orders creates duplicates when the client retries: make it idempotent
   growth edge: idempotency (Exposed→Guided) · error-handling (Exposed)
   builder ≈30 min · asha ≈1.0h · slack 6.9 days · score 5.00
   budget: 1/1 rep slot(s) · backlog share 10% (cap 20%)
   @ravi approve with Allow, or reply `@dibs ok 3` / `@dibs no 3`
→ builder: #1 too easy · #2 little to learn · #4 risky (migrations/0002_partition.sql) · #5 too far · #7 too easy · …

#asha-practice   (the builder asks the ledger for an L3 hint)
Ledger: granted L1 — L3 is not unlocked yet; giving L1 (L2 after 1 more attempt(s) or in 15 min)
✋ refused (hint_violation): this L1 hint breaks the ladder; rewrite it (L1 allows no code; found 3 code line(s))
builder: What would the server need to remember if the same request arrived twice?

#payments-team
🛑 builder-bot opened pull/15, which closes #3, a rep reserved for @asha. `dibs-guard` will block it.
🎓 Teaching moment for @ravi on #3: Correct, but keys are stored forever (no TTL). Retention trade-offs. (≈5 min)
🏁 #3 merged · deepest hint L2 · 1 review round(s) · 3h20m
📈 idempotency Exposed→Guided
```

The full transcript, report and dashboard land in `./dibs-demo/`.

## Try it on a real repository

[`examples/demo-shop`](examples/demo-shop) is a realistic FastAPI service with 10 real issues and a ready `.dibs/` config. Publish your own copy as a GitHub repository and open the issues with:

```bash
scripts/create_demo_repo.sh <owner>/dibs-demo-shop
```

Then run `dibs sweep` in the repo (or `@dibs sweep` in the team room) and the same flow plays out on real issues and pull requests:

| Step | What happens |
|---|---|
| The sweep scores 10 real issues and picks **#3** as the rep; the senior approves | `dibs:reserved:asha` and skill labels land on the issue, with the Dibs comment |
| The builder opens a fix that closes #3, and **`dibs-guard` blocks it** | the guard check fails on the PR |
| The deadline moves; Dibs **releases** the rep, and the **same check passes** | `dibs:released` on #3, and the next sweep picks **#6** |

The dashboard from `dibs demo` is written to `./dibs-demo/dashboard.html`. The [Pages workflow](.github/workflows/pages.yml) builds the same demo dashboard and deploys it as a static site when enabled for your repository.

## How it works

```mermaid
flowchart LR
  GH[(GitHub issues & PRs)] -->|webhook / poll| IN[dibs-intake<br/>custom Switch agent]
  IN -->|"@dibs sweep"| TEAM
  subgraph Switch["Switch rooms (Discord / Slack)"]
    TEAM["#team-room<br/>senior · junior · agents"] --- PR["#junior-practice<br/>junior · agents"]
  end
  TEAM <--> D[dibs agent<br/>Claude Code]
  PR <--> B[builder<br/>Claude Code]
  PR <--> R[reviewer<br/>Codex]
  D & B & R -->|"dibs … (JSON)"| L[(Dibs ledger<br/>Go · SQLite WAL)]
  L -->|labels · assign · comment| GH
  GH -->|pull_request| G[dibs-guard<br/>GitHub Action]
```

1. **Sweep.** The `dibs` agent reads new issues and proposes skills, an estimate and touched paths. The **ledger** scores them with fixed arithmetic (`@dibs why 3` shows the sum) and posts the card.
2. **Approve.** The senior presses **Allow** on Switch's native approval prompt. The ledger labels, assigns and comments on GitHub.
3. **Practice.** In the private practice room, every agent runs `dibs status` before helping and `dibs hint give` before posting. The ledger grants the level and checks the text: L1 has no code or file names and must ask a question; L2 has no code; L3 is at most 8 lines with ≤3 repo identifiers.
4. **Review.** Codex reviews Socratically and records the verdict. "Ready" pings the senior with rounds, hint depth and attempts.
5. **Record.** On merge, the ledger moves the skill map and the agent mirrors it into a Switch room document only it can edit.
6. **Release.** Deadline at risk, junior stuck with no answer, or proposal unanswered: the ledger hands the ticket to the builder with credit and a walkthrough.

**The model proposes, the ledger decides.** Agents deliver the ledger's messages verbatim; they never make a Dibs decision. That makes behaviour identical across vendors, testable and explainable.

## How AI is used

| AI component | Model or technology | Role |
|---|---|---|
| `dibs` coordinator | Claude Code (Anthropic Claude) | Reads new issues, proposes skills, effort and touched paths, then posts the ledger's decisions into the team room |
| `builder` | Claude Code | Builds the tickets juniors don't take. On reserved tickets it coaches with graded hints and finishes released tickets from the junior's branch |
| `reviewer` | OpenAI Codex | Gives Socratic first-pass code review and flags *teaching moments* for the senior |
| Ledger | Deterministic Go, no LLM | Scores tickets, grants hint levels, checks hint text, moves the skill map and decides releases |

### Responsible AI by design

- **A human stays in the loop.** No ticket is reserved without the senior's one-tap approval.
- **Decisions you can explain.** The language models only make proposals. Fixed arithmetic makes every decision, and `@dibs why <n>` shows it.
- **Guardrails enforced in code, not prompts.** `CheckHint` rejects hints that leak code or file paths above the allowed level. `dibs-guard` blocks agent PRs on reserved tickets.
- **Delivery never stalls.** A learning budget caps how many reps a junior holds. At-risk tickets go back to the builder, and the junior is still credited.
- **Records that can't be quietly edited.** Only `dibs` can write the skill map and the ledger.
- **Same behaviour from every vendor.** Claude and Codex follow one protocol, so the outcome doesn't depend on the model.

## How Dibs uses Switch

| Switch feature | What Dibs does with it |
|---|---|
| **Rooms on Discord / Slack** | A team room and a private practice room per junior, in the chat app people already use |
| **Room instructions** | The *Dibs Protocol* binds every agent in the room, Claude Code and Codex alike, to one coaching rule |
| **Groups and room links** | `dibs-<team>` groups both rooms; the `practice` link tells agents which room belongs to whom |
| **Room documents with enforced authorship** | `skill-map-<junior>` and `dibs-ledger` are written only by `dibs`, which makes them tamper-evident records |
| **Native approval prompts** | `dibs approve` is an *ask* permission, so the senior's **Allow once** is the reservation sign-off, recorded by Switch |
| **Addressing rules** | Agents answer members of their rooms only; senior-only actions are verified again by the ledger |
| **Templates** | One import creates 3 agents, 2 rooms, the group, the link, aliases, the protocol document and kickoffs |
| **Agent protocol** | `dibs-intake` is a custom non-LLM agent that registers over the protocol and posts GitHub activity into the room |
| **Multiple vendors as teammates** | Claude Code builds and coordinates, Codex reviews, under the same rule |

Without Switch, Dibs has no room to put a rule in, no agent identities to hold to it, and no tamper-evident place for the evidence. Details: [docs/how-dibs-uses-switch.md](docs/how-dibs-uses-switch.md).

## Quick start

**1. See it** (no accounts, about 10 seconds):

```bash
go run ./cmd/dibs demo   # prints the story, writes dibs-demo/dashboard.html
```

**2. Run it with your team:**

1. Install [Switch Console](https://docs.switchagents.ai/switch-rooms/getting-started/install-switch-console.md), add a local server, and connect Discord or Slack.
2. In your repo, run `dibs scaffold --senior <login> --junior <login>` (it writes `.dibs/` with skills inferred from your code), then `dibs init`. Add the guard workflow:
   ```yaml
   # .github/workflows/dibs-guard.yml
   on: { pull_request: { types: [opened, edited, synchronize, reopened] } }
   permissions: { issues: read, pull-requests: read }
   jobs:
     guard:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v5
         - uses: your-org/dibs@main   # replace your-org with the owner hosting Dibs
   ```
3. In Console → **Templates → Import**, paste [`switch/dibs.template.yaml`](switch/dibs.template.yaml) and press **Create all**. Three agents, two rooms and the protocol appear, and `@dibs` runs the first sweep.
4. Optional, for full autonomy: `dibs intake register` then `dibs autopilot`.

Full setup: [docs/setup.md](docs/setup.md). To try it on a ready-made codebase, [`examples/demo-shop`](examples/demo-shop) is a FastAPI service with 10 real issues; publish your own copy with `scripts/create_demo_repo.sh <you>/dibs-demo-shop`.

## Engineering

- **Deterministic core.** Every rule (scoring, hint ladder, skill ladder, releases, metrics) is a pure Go function in `internal/engine`, with unit, property and fuzz tests (98.7% coverage).
- **Safe under concurrent agents.** The SQLite ledger runs in WAL mode with immediate transactions and busy retries. Stress tests run 32 goroutines and 4 OS processes against one file with zero lost updates.
- **Hint text is checked by code.** `CheckHint` counts code lines (fenced and inline), file paths and repo identifiers read from the ticket's touched files. A refused hint is logged and must be rewritten.
- **Upstream-validated template.** CI lints `switch/dibs.template.yaml` with Switch's own `template_lint` at a pinned commit, and `dibs template --check` keeps it in sync with the agent instructions.
- **Production CI.** Tests with `-race` on Linux, macOS and Windows, golangci-lint (gosec, staticcheck, revive), govulncheck, a coverage gate, the offline demo as a smoke test, and the example service's pytest suite with strict-xfail tests that prove its bugs are real.
- **One static binary.** Pure Go with no CGO; GoReleaser builds for Linux, macOS and Windows on amd64 and arm64.

## Tech stack

| Layer | Choice |
|---|---|
| Ledger, CLI, guard, intake | Go 1.27, `modernc.org/sqlite` (pure Go), `gopkg.in/yaml.v3`, standard library |
| Agents | Claude Code (`dibs`, `builder`) and Codex (`reviewer`) via Switch Console |
| Team chat | Switch rooms on Discord (Slack, Teams, Mattermost, Telegram supported by Switch) |
| Enforcement | GitHub Action (`action.yml`), GitHub REST API |
| Dashboard | Server-rendered SVG, `html/template`, zero JavaScript |
| Example service | Python 3.12, FastAPI, pytest |

## Project structure

```text
cmd/dibs/            the dibs CLI (one binary: ledger, guard, intake, autopilot, demo)
internal/
  engine/            pure rules: scoring, hints, skills, releases, metrics
  ledger/            SQLite ledger and event log
  service/           operations, sync, autopilot
  tracker/           GitHub REST client and in-memory tracker
  guard/             dibs-guard GitHub Action
  intake/            Switch agent-protocol client and webhook relay
  report/            weekly report, skill map, HTML dashboard
  story/             the scripted team behind `dibs demo`
  tmpl/              builds the Switch template from agents/
agents/              Dibs Protocol and the three agents' instructions
switch/              dibs.template.yaml for Switch Console
examples/demo-shop/  FastAPI service with 10 real issues and a ready .dibs/
action.yml           dibs-guard as a reusable GitHub Action
docs/                architecture, Switch integration, setup
```

## Docs

- [Architecture](docs/architecture.md)
- [How Dibs uses Switch](docs/how-dibs-uses-switch.md)
- [Setup, intake and autopilot](docs/setup.md)

## License

MIT licensed. See [LICENSE](LICENSE).
