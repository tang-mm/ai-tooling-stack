# AI Usage Evaluation

Window: from Dec 1 onward. Source: local Copilot session store, 22 sessions, 1,400+ model calls. "Usage units" = `total_nano_aiu` ÷ 1e9. This is the store's own measure, not a billing amount.

## Usage by model

| Model | Effort | Sessions | Calls | Usage units |
|---|---|---|---|---|
| claude-opus-5.5 | high | 4 | 337 | 3,656 |
| claude-sonnet-5.5 | high | 12 | 429 | 1,931 |
| gemini-4-neon | medium | 2 | 75 | 326 |
| gpt-6-astra | high | 1 | 15 | 172 |
| claude-sonnet-5.5 | low | 1 | 39 | 141 |
| claude-haiku-5.5 | medium | 9 | 511 | 89 |
| Other (single calls, no effort set) | — | — | — | 25 |

Opus is about 58% of roughly 6,340 total units. Haiku is about 1.5% of units but 36% of calls.

## Routing: task, model, cost

| Task | Session | Model | Usage units |
|---|---|---|---|
| Docs release process decoupling plan | 875cf987 | Opus, Haiku | 1,944 |
| CI refactor alignment | aa14b2b2 | Opus | 1,090 |
| CI changes and Vale race fix | 299a56f9 | Opus, Sonnet | 1,000 |
| Ulwazi upgrade review | 12f01368 | Sonnet | 542 |
| Remove docs from dev image | cf875462 | Sonnet, Haiku, one low-effort call | 79 |
| MCP prototype build | 626fcf9d | Haiku | 15 |
| Docs layout PR check | 57b34313 | Haiku | 7 |

Multi-part design and CI work used the stronger models. Bounded work used Haiku.

## Cost against delivered value

| Outcome | Evidence | Cost |
|---|---|---|
| Dev image cold build cut 51% (752 s to 367 s) and image 33% smaller (1.506 GB to 1.009 GB) | cf875462, one run per branch, uncontrolled network | 79 units |
| Working docs MCP prototype with 42 passing tests | 626fcf9d | 15 units |
| Vale download race diagnosed from the CI log and fixed with `flock` | 299a56f9 | part of 1,000 |

## Context management

- Cached reads are about 90% of input tokens, for example 51.9M of 56.1M on Opus.
- The largest session (875cf987) made 237 calls and about 63M context tokens. Two other sessions passed 30M each.
- Rule in place: one task per session, handoff prompts for moves (`prompts/handoff/_template.md`), and a retry cap after two failed attempts.

## Findings

1. Most spend is in a few long, high-effort Opus sessions. The long design-and-debug threads cost far more than anything else.
2. Cheap models handled bounded work at a small fraction of the cost.
3. Where a session ran long (875cf987, aa14b2b2, 299a56f9), a handoff or split would have cut context.

## Caveats

- **Intent:** The data doesn't show whether each model was chosen or a default, so "deliberate routing" is unverified.
- **Value:** Cost-to-value ties exist only for the rows above.
- **Billing:** Request multipliers don't map to a price.
- **Measurement:** The 51% cut is one run per branch.
- **Scope:** Sessions from before Dec 1 aren't in the local store.
