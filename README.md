# Rooted

An AI decision partner and decision history for startup product managers. Rooted pulls context from where the team already works, helps the PM weigh the options, and keeps a searchable record of what was decided, why, and what happened next. The PM still makes the call.

This is the product repo for Team 10 (Geckos), Stanford CS 177, Fall 2026. It holds the MVP prototype, a Vite + React app ([decision 0003](docs/decisions/0003-vite-react-prototype.md)) hosted on Vercel ([0011](docs/decisions/0011-host-on-vercel.md)). Sign-in is real (email link, Google or Slack, [0015](docs/decisions/0015-real-sign-in.md)), every agent feature calls Claude through a Python service on Modal ([0016](docs/decisions/0016-ai-on-modal-with-claude.md), in [`ai/`](ai/README.md)), and Slack connects for real ([0017](docs/decisions/0017-real-slack-connection.md)). New accounts start empty; the sample company is the "Explore the demo" workspace ([0018](docs/decisions/0018-empty-workspace-for-real-users.md)). Run the app with `npm ci && npm run dev`. The landing page at [rooted-stanford.vercel.app](https://rooted-stanford.vercel.app/) lives in a separate repo.

## Start here

| If you want to… | Read |
|---|---|
| Understand the product, its scope and open questions | [docs/product/overview.md](docs/product/overview.md) |
| Pick something to build | [docs/product/features.md](docs/product/features.md) (stable feature IDs) |
| Build UI that looks like Rooted | [docs/design/design-language.md](docs/design/design-language.md) |
| See what the team has decided, or still has to | [docs/decisions/](docs/decisions/README.md) |
| Write tests, or learn what "done" means | [docs/engineering/testing.md](docs/engineering/testing.md) |
| Understand the agent code review | [docs/engineering/code-review.md](docs/engineering/code-review.md) |
| Drive a coding agent well | [docs/engineering/agent-workflow.md](docs/engineering/agent-workflow.md) |
| Open a PR | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Work with a coding agent | [AGENTS.md](AGENTS.md), which Claude Code, Codex, Cursor and most other agents load automatically |

## Final pitch

The team's final deliverables for CS 177, December 2026:

- [Pitch deck](docs/pitch/rooted-final-pitch-deck.pdf) (PDF, 14 slides)
- [Demo video](docs/pitch/rooted-demo.mp4) (70 seconds)
- Prototype: [rooted-cs177.vercel.app](https://rooted-cs177.vercel.app/)
