# Cross-Model Routing Guide

This is a current routing heuristic derived from the user's own project evidence. It is not a permanent ranking.

## GPT-6.3 Astra release routing — 2026-12-12

**Public prior, not owner-tested.** [Full report](../research/models/2026-12-12-gpt-6-3-astra-release-baseline.md). This focused update supersedes the older Astra routing recommendation, without rewriting prior personal cases.

| Bottleneck | Initial candidate |
|---|---|
| Serious daily engineering / integration | Astra 6.3 Medium versus Sol 6.2 High; High Astra for harder work |
| Architecture and independent review | Astra 6.3 High; Fable 5.2 remains alternative |
| Visual frontend, 3D, gameplay/animation review | Astra 6.3 Medium/High challenger to Opus/Gemini; test actual visuals and artifacts |
| Bounded routine implementation | Sol or Luna when cheaper accepted-task yield is demonstrated |
| Hard long-running, self-verifiable job | Persistent Astra 6.3 isolated trial, with explicit scope and cost boundaries |
| Lore/dialogue/branching quests | Astra 6.3 Medium/High independent challenger, not proven literary or canon winner |

- AA v5.0.2: Medium 57/$1.01/2.2 min vs Sol 6.2 Max 57/$1.01/12.2 min; High 61/$1.95; Max 64/$6.13 vs Fable 5.2 65/$26.54. These are API benchmark averages, not subscription quota conversions.
- Included Astra usage ~3x 6.2 on eligible plans; initial user logs support it. Fast promotion through Dec 31. A matched short Plus test still found Astra Medium cost twice the displayed five-hour quota of Sol Medium.
- AA hallucination metric worsened; keep source grounding and independent tests. Provider reports some increased scope overreach; constrain permissions. Persistent not automatically stronger than Max.
- Do not convert visual design or personality scores to literary rankings. Use the existing narrative and harness evaluation protocols.

## Fable 5.2 release routing — 2026-11-11

**Public prior only, not owner-observed.** [Full research](../research/models/2026-11-11-claude-fable-5-2-release-baseline.md).

- **Routine high-end coding, writing, source-grounded narrative:** start Opus 5.5 or an appropriately priced Gemini/Claude worker. Anthropic itself recommends Opus 5.5 as the normal daily driver.
- **Unusually difficult architecture / research / Caelmor branching causality and contradictory lore:** Fable 5.2 Medium/High is the new challenger; High scored 62 on independent **v5.0.1** broad index at ~$9.08 per measured task. The older Fable 5.1 figure was from **v4.3**, and cannot be subtracted from this one.
- **Fable 5.2 XHigh/Max:** only if a frozen task requires it. Broad-index XHigh also scored 62 yet cost ~$14.83; Max 65 at ~$26.54.
- **Writing quality:** a private multi-judge script-writing evaluation supports stronger structure at XHigh but *not* improved tone compliance. Its author still preferred Opus 5.5 XHigh on cost/quality; no blinded Caelmor result exists.
- **Subscription:** Reddit reports rapid burn and some compaction issues. Anthropic confirmed correcting certain over-consumption issues and issuing a reset; launch reports cannot establish steady-state quota multipliers.
- **Mythos 5.2:** restricted cybersecurity/biomed use only, not a Caelmor or default general-purpose option.

## Caelmor narrative routing update — 2026-11-08

This is a **public research prior, not a personal bake-off**. The alleged November Opus 5.5 nerf is disputed: Claude Code observational reports show changed behavior, while independent longitudinal general-accuracy tests have not established a broad model regression. See the [full evidence assessment](../research/writing/2026-11-08-opus-5-5-regression-and-caelmor-options.md).

| Caelmor narrative bottleneck | Current candidates |
|---|---|
| Atmospheric lore and NPC voice | **Opus 5.5 High** incumbent; **Gemini 4 Argon High** now-accessible external challenger; **GPT-6 Astra High** independent alternative |
| Complex quest causality and source-constrained arcs | **Fable 5.2 Medium/High** challenger; Opus 5.5 **High versus XHigh** diagnostic |
| Budget revision and dialogue variants | Sonnet 5.5 Medium/High **only if** canon-gated output passes |
| Canon extraction/triage | Haiku 5.5 or deterministic retrieval; independent source-citing review required |
| Unapproved lore proposals | Never treat model invention as established canon without Creative Director approval |

Start with a clean Opus High/XHigh comparison on the same frozen source packet, followed by blind author tests. **Canon conflicts are pass/fail**, and public prose-leaderboard preference is not evidence of Caelmor source accuracy. The 2026-11-01 overlay below is kept for historical context.

## Historical Caelmor writing / narrative public-prior overlay — 2026-11-01

This is **public research, not an owner-tested Caelmor model choice**. [Evidence and discrepancies](../research/writing/2026-11-01-caelmor-creative-writing-model-baseline.md); [matched evaluation](../research/writing/CAELMOR_NARRATIVE_EVAL_PROTOCOL.md).

| Narrative bottleneck | First candidate and challenger |
|---|---|
| Atmospheric lore prose, NPC dialogue | **Claude Opus 5.5 High** first, **GPT-6 Astra High** independent challenger |
| Constrained story structure / longer arcs | **Claude Fable 5.1 High / Opus 5** if accessible; compare with Opus 5.5 |
| Independent canon review | Separate grounded reviewer with source citations; no model alone is canon authority |
| Bulk conversational variants | Test Sonnet 5.5 / 6.1 Sol only after cheaper-output quality is demonstrated on Caelmor tasks |

Public benchmarks disagree. Human Arena favors Opus 5.5; EQ-Bench short favors Astra; constrained short-form favors Fable/Opus. **Canon accuracy must be a hard gate**, and model + harness + effort need separate records. No local model fine-tuning decision follows from these public ranks.

## Route by bottleneck

For procedural 3D work, the [Caelmor owner-observed case](../models/codex/cases/2026-11-02-caelmor-procedural-architecture.md) supports guarded delegation, not a cost ranking: Luna High handled bounded geometry, backend/UI, research and QA under a Sol High integrator. No Medium-vs-High or single-lead control was run. Use scripts for deterministic checks/manifests; retain stronger judgment for global construction/access contracts and actual visual review. Require neutral function/region/status comparisons and human artistic acceptance after technical checks. See the [procedural asset baseline](../research/procedural-assets/PROCEDURAL_ASSET_BASELINE.md) for routing experiments and the validation ladder.

For bounded static marketing sites, the [Keigans Stillwater case](../models/codex/cases/2026-12-01-keigans-stillwater-website-loop.md) provides a single level-B workflow example: Opus-led written creative direction, GPT-6 Luna Medium implementation, a separate review context, correction, full regression rerun, and a human acceptance gate. Six review findings were corrected; 205 browser assertions then passed. Final human acceptance, usage telemetry, and a matched cost/time comparison are absent. Use this as an owner-requested pilot sequence, not a general model or efficiency ranking.

| Task bottleneck | Current best-supported role |
|---|---|
| Product definition / task shaping | ChatGPT |
| Large end-to-end repo implementation with mature specs | Codex with a high-capability configuration when the integration burden justifies it |
| Routine bounded implementation | Codex with a cost-efficient capable configuration such as the observed Terra High workflow |
| Bounded static marketing site with an explicit creative direction | Opus handoff → GPT-6 Luna Medium implementation → independent review → correction → human acceptance; provisional single-case evidence only |
| Architecture/governance judgment | High-reasoning ChatGPT/Claude reviewer |
| Live Studio/Blender integration | Claude Code or another code agent with the relevant MCP/environment access |
| 3D base generation | Tripo 3D |
| Repeatable 3D cleanup/validation | Blender scripts/tools + human/agent review |
| Deterministic formatting/validation | Code/scripts, not an LLM |
| Final product acceptance | Human playtest/use |

## OpenAI public-prior overlay — 2026-09-24

This subsection is **research guidance, not owner-observed evidence**. See `research/openai/2026-09-24-reddit-field-guide.md`.

| Bottleneck | Current OpenAI prior | Confidence |
|---|---|---|
| Ambiguous architecture / difficult integration | GPT-6 Astra Medium/High | Medium-high |
| Serious daily coding / agentic work | GPT-6 Sol Medium/High | Provisional; launch-week behavior is contested |
| Bounded bulk implementation from a clear plan | GPT-6 Luna High/XHigh | Provisional; strongest cost-efficiency candidate |
| Known difficult engineering where GPT-6 Sol misbehaves | GPT-5.6 Sol | High as a behavioral fallback |
| Moderately ambiguous routine repo work | GPT-5.6 Terra High | High owner evidence; public API economics are weaker |
| Legacy cheap-worker behavior | GPT-5.6 Luna | High as a fallback, not the economic default |

Important:

- GPT-6 Sol/Luna are primarily **cost-efficiency** releases so far, not clean across-the-board quality wins over 5.6.
- Astra Max is not the default. Independent benchmarks show strong diminishing returns above Medium/High.
- Luna is cheap only when verification is cheap. Retry/reviewer cost can erase token savings.
- GPT-6 Sol/Luna had only about two days of public use when this overlay was written, so Reddit consensus remains provisional.
- Keep 5.6 models routable until matched owner tests demonstrate that the GPT-6 replacement is behaviorally better on the relevant workflow.

## Anthropic public-prior overlay — 2026-09-24

This subsection is **research guidance, not owner-observed evidence**. See `research/anthropic/2026-09-24-reddit-field-guide.md`.

| Bottleneck | Current Anthropic prior | Confidence |
|---|---|---|
| Serious daily Claude Code | Opus 5.5 Medium/High | Provisional; very strong launch signal |
| Architecture / orchestration | Fable 5.1 High/XHigh or Opus 5.5 High | Medium-high |
| Known-behavior repo implementation | Opus 4.8 | High behavioral confidence |
| Bounded normal implementation | Sonnet 5 Low/Medium/High | High, with strict effort control |
| Search/read/classify/explore | Haiku 4.5 | High utility-role confidence |
| Adversarial QA | Opus 5 can have niche value | Medium; poor authoring prior |
| Restricted high-risk research | Mythos 5.1 / verified Opus access | Access-dependent |

Important:

- Opus 5.5 is currently the strongest public-prior Claude default, but it is only days old.
- Fable 5.1 is best treated as scarce judgment/review, not bulk implementation.
- Opus 5 is the strongest Claude waste-trap candidate because human correction/readability costs undermine its benchmark strength.
- Sonnet 5 is not automatically cheap; Max effort can cost more per finished benchmark task than older Opus.
- Haiku 4.5 is useful inside Claude Code for retrieval/exploration, but Anthropic currently lacks an obvious equivalent to GPT-6 Luna's modern low-cost worker economics.
- Opus 4.8 remains routable because mature human and owner evidence supports its practical judgment.

## October 2026 model-release overlay

This is current **public-prior research**, not owner-observed evidence. See `research/models/2026-10-04-new-model-release-update.md`.

| Bottleneck | Current public prior | Confidence |
|---|---|---|
| Highest-judgment architecture / ambiguous integration | Claude Opus 5.5 High or GPT-6 Astra Medium/High | Medium-high |
| Serious daily OpenAI coding | GPT-6.1 Sol High/XHigh | Medium-high |
| Well-scoped Claude implementation | Claude Sonnet 5.5 Medium/High | Medium-high |
| Cheapest bounded worker | GPT-6 Luna High/XHigh | Medium-high |
| Owner-proven Claude Code fallback | Opus 4.8 High | High personal evidence |
| Frontier Google option | Gemini 4 Argon | Low until broad access |

Changes from the September 24 prior:

- **GPT-6.1 Sol supersedes GPT-6 Sol.** Independent evidence now puts it close to Astra at much lower task cost; the main community complaint is wall-clock speed.
- **Claude Sonnet 5.5 supersedes Sonnet 5.** It is now the strongest Anthropic worker prior at Medium/High effort.
- **Sonnet 5.5 Max is a waste-risk.** It reaches frontier quality partly by spending extraordinary output/reasoning tokens.
- **Gemini 4 Argon is watchlist-only.** Its benchmark profile is frontier-class, but access is too restricted for mature human evidence.
- **Haiku 5.5 and DeepSeek V4.1 Pro remain unreleased/watchlist items.** Do not route work to them yet.

Priority owner comparisons:

1. GPT-6.1 Sol High/XHigh vs Opus 5.5 High on the same serious repository task.
2. Sonnet 5.5 High vs GPT-6.1 Sol High on a well-scoped implementation.
3. Sonnet 5.5 High vs Opus 5.5 High in Claude Code.
4. Argon vs the above only after broad access exists.

## Harness-efficiency overlay — 2026-09-24

This subsection is a researched prior, not owner-observed proof. See `research/harnesses/2026-09-24-token-and-window-efficiency.md`.

| Goal | Current harness prior |
|---|---|
| Maximize OpenAI subscription coding allowance | Codex CLI with a minimal tool/MCP surface |
| Maximize Claude subscription coding allowance | Claude Code CLI with healthy caching and constrained tools/subagents |
| Non-agentic Claude writing/research | Claude Chat/Desktop rather than a coding-agent loop |
| Desktop/app-integrated Claude work | Cowork when environment interaction is the reason to use it |
| Cross-provider/API overflow | Cline or OpenCode with verified prompt caching |
| IDE + first-party subsidized models | Cursor |
| Maximum production control | Direct API/Agents SDK with explicit cache/tool/context management |

Important:

- a native subscription harness can be economically superior even when it consumes more visible tokens because the subscription subsidizes inference;
- a third-party API harness can be cheaper per accepted task only if caching, context, tools, and retries are well controlled;
- tool/MCP bloat can materially increase cost;
- subagents multiply model calls and should be used for real parallelism;
- compaction can save context while simultaneously breaking cache reuse;
- the target metric is accepted work per scarce resource, not prompts or raw tokens.

Priority owner experiments are Codex CLI vs Desktop, Claude Code vs Desktop/Cowork where tasks are comparable, minimal vs full MCP/tool catalogs, and native subscription vs Cline direct API.

## The routing pattern that appears most efficient

### Build

Use a capable implementation model with:

- repository source of truth
- clear mission
- hard guardrails
- enough autonomy to finish

### Review

Use an independent strong reasoning model to inspect:

- architecture
- edge cases
- cross-system integration
- silent assumptions
- test gaps

### Correct

Send the implementer a **narrow correction task** grounded in specific review findings.

### Playtest

Use the product as a user.

Convert real friction into the next task.

This loop repeatedly appears more useful than trying to make one giant prompt eliminate all future defects.

## Do not route by prestige

The corpus contains multiple warnings against "always use the biggest model":

- Terra High produced strong bounded implementation at attractive cost.
- GPT-6 Luna is now the strongest public-prior worker candidate, but its launch-week instruction-following evidence is mixed.
- GPT-6 Astra effort selection matters: Medium/High captures most benchmark capability before Max-level cost.
- Astra Low appeared more economically useful in reviewer/orchestrator roles than as the owner of an enormous implementation wave.
- deterministic transformations should be scripts.
- Tripo is useful for raw geometry but cannot guarantee production readiness.
- live environment access can matter more than raw reasoning score.

## Prompt-size rule

If the repository already contains the details, the task prompt should usually get **shorter**, not longer.

A strong autonomous prompt typically needs:

- mission
- source of truth
- non-negotiable boundaries
- useful external references
- permission to use engineering judgment
- completion evidence standard

Detailed behavior should remain in durable project docs where every future agent can inspect it.

## When to use more prescriptive prompts

Prescriptive prompts are still useful when:

- fixing a known defect list
- performing a migration with exact invariants
- changing only a bounded surface
- preserving an approved architecture
- reviewing a specific PR
- executing a high-risk operation where freedom is undesirable

The Agentic AI lesson is not "always be vague." It is "match task freedom to task maturity."
