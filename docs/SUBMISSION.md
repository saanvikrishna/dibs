# Dibs: SLAY HACKS 2026 submission

**Tagline:** Your AI teammates call dibs on the right work for your juniors. The AI does the work, and your juniors still get the reps.

**Themes:** Education · Intelligent agents · Responsible AI · Productivity

---

## 1. Project name and overview

**Dibs** runs AI coding agents (Claude Code and Codex) as teammates on a software team. Its key move is to **hold back** the tickets a junior engineer would learn most from. On those tickets the agents switch from doing the work to coaching: they give graded hints and never the answer. A GitHub Action enforces this, so an agent can't quietly close a junior's ticket. A dashboard shows the junior getting more independent week by week.

## 2. Problem and solution

**The problem.** Agents can now close an entry-level ticket in 20 minutes, so juniors never get the 3-hour version, and that is how juniors become seniors.

- Employment for 22–25-year-olds in the most AI-exposed jobs, including software development, fell **13%** compared with older workers (Stanford Digital Economy Lab, *Canaries in the Coal Mine*, 2025).
- Mentoring runs on senior engineers' time, which is the scarcest resource on the team. Most of it goes on first-pass guidance rather than the moments that really need a senior.

**Who it's for.** Engineering teams that use AI coding agents and are hiring or growing junior engineers, plus their leads, who must ship and grow people at the same time.

**The solution.** Most agent workflows ask *how do people hand work to agents?* Dibs asks the opposite: *which work should the agents hand back?*

1. **Pick the right rep.** Each new issue is scored against the junior's evidence-based skill map. Dibs picks the one just beyond what they can do now, with low risk and real time before the deadline. The senior approves with one tap, and everything else goes to the builder agent.
2. **Coach without solving.** On a reserved ticket, every agent gives graded hints (L1 nudge → L4 analogy). Deeper hints unlock only after honest attempts, and code checks every hint before it is posted.
3. **Enforce it.** `dibs-guard` blocks any PR that closes a reserved ticket unless the junior wrote it.
4. **Spend senior time where it counts.** Codex does a Socratic first-pass review. The senior is pinged only for *teaching moments* (about 5 minutes each) and the final sign-off.
5. **Prove the growth.** Each merged rep moves the skill map from Unseen → Exposed → Guided → Independent → Fluent. A weekly report and dashboard track hint depth, independence and senior minutes saved.
6. **Never stall delivery.** A learning budget limits how many reps a junior holds. If a deadline is at risk, the builder finishes from the junior's branch and credits them.

## 3. AI implementation

| Component | Technology | What it does |
|---|---|---|
| `dibs` agent | Claude Code (Anthropic) | Triages issues by proposing skills, effort and touched files, and relays the ledger's decisions in chat |
| `builder` agent | Claude Code | Builds non-learning tickets, coaches on reserved ones and finishes released tickets |
| `reviewer` agent | OpenAI Codex | Socratic code review that flags teaching moments |
| Ledger | Go, SQLite WAL (deterministic, no LLM) | Scoring, the hint ladder, hint-text checks, skill progression, releases and metrics |
| Orchestration | Switch rooms on Discord or Slack | Shared room rules for agents from different vendors, approval prompts and records only `dibs` can write |
| Enforcement | GitHub Action, GitHub REST API | Blocks PRs, applies labels and assignments |

**The key design choice: the model proposes and the ledger decides.** The language models do what they do best: read issues, estimate effort, coach and review. Pure, tested Go functions make every decision that affects a person's work. Decisions can be explained (`@dibs why 3` prints the score), reproduced and tested, and they are the same whichever vendor's model is in the room.

**Responsible use:**
- A human approves every reservation.
- Guardrails live in code. For example, an L1 hint containing code is refused and has to be rewritten.
- Only `dibs` can write the skill map and the ledger, so neither can be quietly changed.
- The learning budget and automatic release mean the junior's growth never costs the team a deadline.

## 4. Working demo

There are no accounts or API keys to set up, and it takes about 10 seconds:

```bash
git clone <repo-url> && cd dibs
go run ./cmd/dibs demo
```

This plays a team's week through the real engine and writes a transcript, a weekly report and `dibs-demo/dashboard.html`.

To see the full flow on real GitHub issues and PRs, publish [`examples/demo-shop`](../examples/demo-shop) with `scripts/create_demo_repo.sh <owner>/dibs-demo-shop` and run `dibs sweep`. You'll see the sweep reserve #3, `dibs-guard` block the builder's PR, and the guard pass after a release.

## 5. Screenshots

- Ramp dashboard: [`docs/assets/dashboard.png`](assets/dashboard.png) (hint depth falls from L2.0 to L0.7, independence rises 75 points, 385 senior minutes saved)
- Architecture: [`docs/architecture.svg`](architecture.svg)
- Chat transcript: see "See it work" in the [README](../README.md#see-it-work)

## 6. Source code

The repository includes the README, the [setup guide](setup.md), the [architecture](architecture.md) and an MIT license.

- One static Go binary (`cmd/dibs`) that holds the ledger, CLI, guard, intake, autopilot and demo
- Tests with `-race` on Linux, macOS and Windows; golangci-lint, govulncheck and a coverage gate
- GoReleaser builds for 6 platform/architecture targets

## 7. Demo video script (about 3 minutes)

| Time | Shot | What to say |
|---|---|---|
| 0:00–0:25 | Title, then the Stanford statistic | "AI agents now do the work juniors used to learn on. Without that work, there are no future seniors." |
| 0:25–0:50 | README "What Dibs does" | "Dibs flips the question: which work should the agents hand *back*?" |
| 0:50–1:50 | Terminal: `go run ./cmd/dibs demo` | Show the DIBS card, the refused hint, the guard blocking the bot's PR, the teaching moment and the skill moving up. |
| 1:50–2:20 | Open `dibs-demo/dashboard.html` | "Hint depth falls, independence rises, and the senior saved 385 minutes." |
| 2:20–2:45 | Architecture diagram | "The model proposes and the ledger decides: explainable, enforced in code, with a human in the loop." |
| 2:45–3:00 | Close | "Dibs: the AI does the work, and your juniors still get the reps." |

## Inspiration

Every team we talked to had the same quiet worry: agents are great at entry-level tickets, and entry-level tickets are how people learn. We wanted AI to grow engineers instead of replacing the first rung of the ladder.

## Challenges we ran into

- **Agents want to help too much.** A prompt alone could not stop a model from writing the answer, so we moved the rule into code with `CheckHint` and `dibs-guard`.
- **Several agents writing at once.** The SQLite ledger needed WAL mode, immediate transactions and retries. We stress-tested it with 32 goroutines and 4 processes and lost no updates.
- **Teaching without slowing delivery.** The learning budget and automatic release with credit solved this.

## Accomplishments we're proud of

- A single 10-second command shows the whole story using the real engine.
- Claude and Codex work together under one rule, and behave the same either way.
- Growth is measured from evidence rather than self-reported.

## What we learned

LLMs are excellent at proposing and coaching, but people's careers deserve decisions that are deterministic, explainable and auditable. Splitting proposals from decisions made the system both more trustworthy and easier to test.

## What's next

- Skill maps for more languages and domains, inferred from repository history
- Jira and Linear intake alongside GitHub
- Team-level insights for engineering managers on ramp time and mentoring load

## Built with

`go` · `sqlite` · `claude-code` · `anthropic-claude` · `openai-codex` · `github-actions` · `github-api` · `switch` · `discord` · `slack` · `fastapi` · `python` · `pytest` · `goreleaser`
