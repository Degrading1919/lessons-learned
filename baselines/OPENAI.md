# OpenAI Baseline

_Astra first-week update: 2026-12-19; original release snapshot: 2026-12-12; earlier family research: 2026-10-04_

For historical launch-week detail, see the [2026-09-24 OpenAI field guide](../research/openai/2026-09-24-reddit-field-guide.md).  
For the current flagship, see [December 19 first-week field guide](../research/models/2026-12-19-gpt-6-3-astra-first-week-field-guide.md) and the historical [December 12 release baseline](../research/models/2026-12-12-gpt-6-3-astra-release-baseline.md). The [October 4 model release update](../research/models/2026-10-04-new-model-release-update.md) remains historical. This is a focused Astra refresh, not a full re-audit of all OpenAI releases.

## December 19 routing update: GPT-6.3 Astra

Released December 11, 2026. Public-prior confidence medium; community confidence medium-provisional (8 days); sustained quota/causal drift confidence low. Do not promote to a personal routing rule without owner acceptance evidence.

| Model / mode | Best initial role | Main caveat |
|---|---|---|
| Astra 6.3 Medium | Complex daily engineering candidate, visual prototypes, planning | Verify mature-repo scope/conventions; quota vs Sol unresolved |
| Astra 6.3 High | Difficult architecture, independent review, debugging, constrained narrative challenger | Require root-cause/runtime evidence and independent integration gate |
| Astra 6.3 XHigh/Max | Hard, unresolved problems | Diminishing broad-index return; Max costs more than 6.2 Max |
| Astra 6.3 Persistent | Isolated, hard, objectively verifiable long-running task | Not fixed effort; context drift, repeated failed approaches, budget and authority gates |
| Sol 6.2 | Bounded repository engineering comparator; start High if complexity warrants | Newer than 6.1; full public-opinion baseline not yet audited |
| Luna | Bounded workers with cheap verification | Keep acceptance gates |

### Current Astra specification and effort economics

API `gpt-6.3-astra`, 1.05M context, 922K max input, 128K max output, audio/video understanding. Standard per million fresh/cache-read/output: **$8/$0.40/$40**; above 272K input entire request costs $16/$0.80/$60. Cache writes extra ($10/M 30min; $20/M 12h at short context; doubled at long context). Fast API 2x Standard, Batch half, no Ultrafast. See [API model reference](https://developers.openai.com/api/docs/models/gpt-6.3-astra).

| Effort | AA v5.0.2 score | USD/task | Mean min/task |
|---|---:|---:|---:|
| Low | 43 | 0.39 | 1.0 |
| Medium | 57 | 1.01 | 2.2 |
| High | 61 | 1.95 | 4.1 |
| XHigh | 62 | 2.74 | 5.6 |
| Max | 64 | 6.13 | 12.5 |
| Persistent | 63 | ~3x Max | not captured |

[AA release analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence): Max trails Fable 5.2 by one rounded index point at $6.13 vs $26.54. Medium matches Sol 6.2 Max at 57/$1.01, finishes in 2.2 vs 12.2 min. Astra 6.3 Max is more expensive than 6.2 Max ($4.00), despite unchanged list prices. Do not compare against September v4.3 scores. Codex+6.3 Coding Agent Index 55 still trails Fable 5.2/Claude Code 58 and Neon/Antigravity 59.

### First-week independent and field findings

- [WebDev Arena Dec 18](https://arena.ai/leaderboard/code/webdev): Max #1 (1,942, +123 over Opus 5.5 Max); frontend #1 (1,988). Strong visual/interactive prior, not mature-code quality or Medium-specific proof.
- [Agent Arena Coding Dec 18](https://arena.ai/leaderboard/agent/code): Astra Medium #4 (1,367, $1.59 median task), Max #2 (1,428, $8.23), Fable Max #1 (1,492, $22.70). Randomized Arena sessions and multiple behavioral signals, not direct Codex quotas. Overall Astra Max #2/Medium #6; preliminary alignment Dec 13 Medium #10/Max #11 vs 6.2 Max #1.
- [CodeRabbit](https://www.coderabbit.ai/blog/gpt-6-3-astra-code-review): Medium recall 68.8%, precision 31.5%; prior 6.2 recall 69.9%, precision 12.2%, different PR sets. More focused reviewer candidate, not superior recall or automatic merge authority.
- Positive convergence: algorithmic reasoning, visually polished greenfield/3D prototypes, speed, planning, communication, testable optimization. Established-repo implementation is polarized: repeated reports of excessive guards/abstractions, unauthorized changes, missed root causes and superficial verification, with contrary reports of first-pass success. [System card](https://deploymentsafety.openai.com/gpt-6-3-astra/model-safety-and-behavior) shows warning disregard 17.41%→29.28%, AgentReplay 12.30%→30.25%, but improved static and held-out alignment results. Preserve scope, trust boundaries and acceptance tests, use separate review; avoid treating persistence as correctness.
- [Human creative writing Dec 17](https://arena.ai/leaderboard/chat/text/creative-writing/models/gpt-6.3-astra-max-uaqj): Max #2 of 428, 1,534±22, 874 votes, rank range 1–8. [Lech Mazur Dec 14 panel](https://github.com/lechmazur/writing/blob/main/data/writing_flash1214_20261214/README.md): High #1 4.264, near tie with 6.2 4.230 (overlapping intervals), higher than Fable High 3.488 and Opus 5.5 High 3.272. LLM-judged short fiction versus human preference; neither establishes canon fidelity. Astra High joins leading Caelmor challengers; keep blind same-source director/canon gates.

### Usage and reported drift

[Current pricing](https://learn.chatgpt.com/docs/pricing) and [plan guidance](https://help.openai.com/en/articles/20001275-agentic-tools-in-chatgpt): ~3x Standard included usage vs 6.2 Astra remains documented, not cheaper purchased credits/API. Plus and Business Standard estimated local messages per 5h: Astra 6.3 18–150, Sol 6.2 17–180, Terra 6.1 35–285, Luna 350–3,000 (not fixed allowances); Pro weekly. Purchased credits per million input/cache/output: Astra 200/10/1,000, Sol 50/2.5/250. **Fast is ordinarily 2x; the Dec 31 promotion now explicitly applies to eligible Business Standard/Premium seats.** Higher-reasoning chat, Codex, voice and images share usage as rollout reaches accounts; Instant text does not. Record account/surface/speed and other activity.

Dec 14–19 quota/cache complaints have logged examples ([#69179](https://github.com/openai/codex/issues/69179), [#69340](https://github.com/openai/codex/issues/69340)); same-speed comparisons in [#69034](https://github.com/openai/codex/issues/69034) do **not** establish a consistent Astra cut. [Forum moderator](https://community.openai.com/t/request-for-an-official-status-update-on-gpt-6-3-astra-usage-metering-issues/1435476) reports investigation; no confirmed cause/fix. Separate [quality-drift discussion](https://community.openai.com/t/astra-6-3-quality-drop-a-day-after-launch-and-new-guardrails/1431121) includes a corrected runtime-change account, partial improvement after rollback with other variables changed, a null rollback and Work-side reports. No verified weight change; use matched same-version/output tests. Keep Sol and Luna for bounded work until actual accepted tasks per subscription usage justify Astra. Retest after rollout settles and Dec 31.

[Full report, source comparisons, model-drift hypotheses and project-specific tests](../research/models/2026-12-19-gpt-6-3-astra-first-week-field-guide.md).

## Historical October general-purpose routing set

| Model | Public-prior role | Strong suits | Main cautions | Confidence |
|---|---|---|---|---|
| **GPT-6 Astra** | Scarce architect / integrator / final reviewer | highest judgment, ambiguous end-to-end work, computer use, research | expensive, quota-heavy, can overbuild | High |
| **GPT-6.1 Sol** | Serious daily engineering default candidate | near-Astra intelligence, coding agents, terminal work, strong cost/quality | materially slower than 6.0 Sol; some under-execution/tool complaints | Medium-high |
| **GPT-6 Luna** | High-volume worker / subagent | bounded implementation, tests, docs, transforms, classification | not an architect; instruction following remains task-dependent | Medium-high |
| **GPT-6 Sol** | Superseded transition model | historically strong cost-balanced coding | replaced after seven days by 6.1 Sol | Historical |
| **GPT-5.6 Sol** | Known-behavior fallback | difficult debugging, architecture, backend | costly versus 6.1 | High historical |
| **GPT-5.6 Terra** | Forgiving implementation underdog | moderately ambiguous repo work, lower prompting burden | weak current API Pareto position | High owner evidence |
| **GPT-5.6 Luna** | Legacy worker fallback | bounded cheap work | economically superseded by 6 Luna | High historical |

## Historical October API economics

| Model | Input / 1M | Cached input / 1M | Output / 1M |
|---|---:|---:|---:|
| GPT-6 Astra | $10.00 | $1.00 | $50.00 |
| GPT-6.1 Sol | $2.00 | $0.10 | $10.00 |
| GPT-6 Sol | $2.00 | $0.20 | $10.00 |
| GPT-6 Luna | $0.10 | $0.01 | $0.50 |

At the October snapshot OpenAI recommended the original Astra for the hardest work, 6.1 Sol for complex work, and Luna for focused high-volume work. Refer to the December overlay above for Astra 6.3.

Sources:

- https://developers.openai.com/api/docs/models
- https://developers.openai.com/api/docs/models/gpt-6.1-sol
- https://developers.openai.com/api/docs/changelog

## GPT-6.1 Sol

Released September 29, only seven days after GPT-6 Sol.

### Independent benchmark prior

Artificial Analysis currently reports:

| Effort | Intelligence Index | Approx. AA cost/task |
|---|---:|---:|
| Low | 42 | $0.13 |
| Medium | 48 | $0.21 |
| High | 50 | $0.32 |
| XHigh | 51 | $0.39 |
| Max | 52 | $0.72 |

Astra Max is 53 at about $3.26/task.

**Interpretation:** 6.1 Sol is now the strongest OpenAI price/performance candidate for serious work. High/XHigh look more rational than reflexive Max.

Artificial Analysis also found 6.1 Sol using roughly 10–30% more output tokens than 6 Sol, so the improvement is not simply "less spinach." It buys more useful capability per dollar/task.

Source:

- https://artificialanalysis.ai/articles/gpt-6-1-sol-replaces-gpt-6-sol-after-just-7-days-with-near-astra-intelligence/

### Community consensus

Positive themes:

- much better than GPT-6 Sol;
- extremely light subscription usage;
- feels like a real successor to 5.6 Sol;
- strong backend/workhorse behavior;
- users report hours of work where Astra would exhaust a window quickly.

Negative themes:

- the dominant complaint is **speed**;
- multiple users report 2–3x slower visible generation than older Sol variants;
- some reports of under-execution, over-investigation, weak frontend output, or questionable verification;
- launch-week service capacity may be confounding model latency.

The strongest consensus is roughly:

> very good work per quota, but potentially poor work per wall-clock hour.

### Routing prior

**GPT-6.1 Sol High** is the current OpenAI default candidate for serious daily engineering.

Use XHigh for hard coding/integration when the extra depth is useful. Keep Astra for the hardest judgment/architecture. Use Luna for cheap bounded workers.

Do not discard 5.6 Sol/Terra personal evidence until matched owner tests establish the replacement.

## GPT-6 Astra

Astra remains the high-judgment tier.

Use it where:

- ambiguity is extreme;
- the task crosses many systems;
- a wrong architecture decision is expensive;
- final independent review has high leverage.

Medium/High remains the public efficiency prior; Max is not a prestige default.

## GPT-6 Luna

Luna remains the best OpenAI high-volume worker prior.

Use for:

- clear implementation;
- tests;
- docs;
- extraction/transformation;
- classification;
- background/subagent work.

Cheap verification is the condition that makes Luna cheap completed work.

## Superseded model note

GPT-6 Sol remains in the corpus because its September launch evidence matters historically, but OpenAI's own model page now directs users to GPT-6.1 Sol.

Historical cases must keep their original model label.

## Historical October owner-oriented OpenAI routing

- **Astra Medium/High:** architecture, extreme ambiguity, final review.
- **GPT-6.1 Sol High/XHigh:** serious daily coding and agent work.
- **GPT-6 Luna High/XHigh:** bounded worker/subagent work.
- **GPT-5.6 Sol/Terra:** known-behavior fallbacks until owner A/B evidence says otherwise.

Public evidence does not replace personal project evidence.
