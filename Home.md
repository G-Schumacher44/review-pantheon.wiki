# Docs index

| Doc | Description |
|---|---|
| [DESIGN.md](Design) | The contract. Hard rules, the verdict schema, security posture, configuration keys, and the surface-differences table every agent and provider lane is required to follow. Fix-round history lives in git, not here. |
| [DESIGN.template.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/docs/DESIGN.template.md) | The skeleton the `design-contract` skill points at when authoring a new binding contract doc — hard rules, data/verdict contract, security posture, deliberately-absent, layout. |
| [SETUP.md](Setup) | Install, the zero-token `--dry-run` demo, first live run, and troubleshooting (draft skips, UNVERIFIED causes, timeouts, force-push fallback). Points into CLI.md for flag reference rather than re-explaining it. |
| [CLI.md](CLI) | The full `pantheon` CLI reference: every flag, every `gate.conf` key, the execution tiers, the follow-up-mode state model, exit codes, reading a verdict comment, and worked examples. |
| [RELEASING.md](Releasing) | The operator's release ceremony — dev→main promotion, tagging, moving the `v1` major tag, and the release gate `.github/workflows/release.yml` runs before publishing. |
| [CONTRIBUTING.md](Contributing) | Ground rules (PRs only, the review-loop contract), dev setup, the test suites, shellcheck/container-verify expectations, and design constraints contributors must respect. |
| [SECURITY.md](Security) | Supported surface, how to report a vulnerability privately (GitHub security advisories), and the honest scope notes on the `readonly`/`trusted` execution tiers. |
| [REVIEW_RULES.example.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/REVIEW_RULES.example.md) | The shipped starting point for a house-spec: blocker-class rules Artemis and Apollo check on every PR. Copy to `REVIEW_RULES.md` at your repo root and edit it to match your team's actual rules. |
| [agents/artemis.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/agents/artemis.md) | Gate agent — the hunter. Reviews the diff itself for correctness risks, untested failure paths, shortcuts, and house-rule violations. |
| [agents/apollo.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/agents/apollo.md) | Gate agent — the verifier. Audits the claim of completed work against git reality. |
| [agents/socrates.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/agents/socrates.md) | Counsel agent — options analyst. Maps distinct approaches and a go/no-go call before anything is built. |
| [agents/diogenes.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/agents/diogenes.md) | Counsel agent — simplicity auditor. Assumes it works; asks only whether it's more than it needs to be. |
| [agents/plato.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/agents/plato.md) | Counsel agent — coherence auditor. Assumes it works; asks whether it has one consistent shape or drifting sprawl. |
| [skills/gate/SKILL.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/skills/gate/SKILL.md) | Claude Code skill — operating the gate from a session: dry-run first, reading the combined verdict, follow-up mode, findings discipline. |
| [skills/counsel/SKILL.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/skills/counsel/SKILL.md) | Claude Code skill — convening the counsel tier: which lens when, invocation, anti-patterns. |
| [skills/spec-driven/SKILL.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/skills/spec-driven/SKILL.md) | Claude Code skill — the transferable spec-driven methodology, for any adopting repo. |
| [skills/design-contract/SKILL.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/skills/design-contract/SKILL.md) | Claude Code skill — authoring a binding contract doc (DESIGN.md-style): what to include, what to leave out. |
| [docs/README.md](Home) | This index. |

See the root [README.md](https://github.com/G-Schumacher44/review-pantheon/blob/dev/README.md) for the quickstart, the panel, and how the gate stays honest.


---
*Generated from the repo's gated `docs/` by `sync-wiki.py` — do not edit this wiki directly; hand edits are overwritten on the next sync. Changes land via pull request to [the repository](https://github.com/G-Schumacher44/review-pantheon), where the review gate sees them.*
