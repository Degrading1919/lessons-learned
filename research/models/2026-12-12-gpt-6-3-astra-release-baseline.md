# GPT-6.3 Astra — release baseline

**Research date:** 2026-12-12 | **Release:** 2026-12-11 | **Evidence:** public prior only, launch-day community sample. No owner-executed matched evaluation is implied.

**Follow-up (2026-12-19):** See the [first-week field guide](2026-12-19-gpt-6-3-astra-first-week-field-guide.md) for human-rated writing, agent coding/visual evidence, conflicting established-repo experiences, shared usage and reported regression incidents. Current Fast-at-Standard promotion is documented for eligible Business Standard/Premium only. The launch measurements below remain historical.

## Decision summary

Astra 6.3 is the first Astra generation in this corpus worth testing as a regular high-judgment implementation model, not just an expensive emergency escalation. The decisive changes are the advertised 3x included subscription usage versus 6.2, strong Medium/High economics, improved visual work and new audio/video perception. It is not a universal replacement for Sol, Luna, Opus or Fable. Source accuracy, scope discipline, real-world implementation quality, and sustained quota economics still require verification.

## Product specification and pricing

Source: [OpenAI launch, Dec 11](https://openai.com/index/introducing-gpt-6-3-astra/), [API model reference](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [Work/Codex help](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex).

- Exact API ID: `gpt-6.3-astra`. Rolling out to Plus, Pro, Business, Edu and Enterprise, ChatGPT/Work and Codex; availability may differ by client/workspace. CLI version 0.177.1+ per [enterprise guidance](https://help.openai.com/en/articles/11165333-chatgpt-enterprise-and-edu-models-and-limits).
- 1,050,000 token context; max input 922,000, max output 128,000; May 18, 2026 knowledge cutoff. Text/image/audio input and video inspection through Responses API tool; text output. Do not confuse model understanding with a native video-generation model.
- Fixed effort: Low, Medium, High, XHigh, Max. Persistent is an alternative reasoning configuration, not another fixed effort.
- Standard short-context API prices per million: $8 fresh input, $0.40 cache read, $10 30-minute cache write, $20 12-hour cache write, $40 output. Same core prices as 6.2 Astra.
- Above 272,000 input tokens, the **entire request** is priced at $16 fresh/$0.80 cached/$20 30-minute write/$40 12-hour write/$60 output. Large lore dumps and tool histories can cross this boundary. The nominal context size is not a free memory budget.
- Batch half Standard; Fast twice Standard at the same context length; Ultrafast unsupported on 6.3. OpenAI advertises 25% faster serving in Standard/Fast versus predecessor. API metering is separate from subscription accounting.

## Independent intelligence and efficiency

[Artificial Analysis release analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) and [model/provider pages](https://artificialanalysis.ai/models/gpt-6-3-astra), [provider table](https://artificialanalysis.ai/providers/openai/), retrieved Dec 12. Intelligence Index **v5.0.2**; do not compare numerically against older v4.3 launch numbers.

| Setting | Rounded intelligence | API cost/task | Output tokens/task (approx.) | Mean minutes/task where verified |
|---|---:|---:|---:|---:|
| Low | 43 | $0.39 | 3.13K | 1.0 |
| Medium | 57 | $1.01 | 7.94K | 2.2 |
| High | 61 | $1.95 | 14.0K | 4.1 |
| XHigh | 62 | $2.74 | 20.2K | 5.6 |
| Max | 64 | $6.13 | 44.6K | 12.5 |
| Persistent | 63 | about 3x Max (~$18.4; derived, not exact quote) | 83.5K | not captured |

These are weighted benchmark averages, not production task quotes or subscription costs. Four effort configurations are on AA's cost/intelligence frontier. Medium is the compelling general starting point; High for substantial complexity; XHigh/Max for demonstrated need. Max costs 3.14x High for 3 rounded index points.

Matched current-index comparisons:

| Model | Effort | Intelligence | Cost/task | Minutes/task |
|---|---|---:|---:|---:|
| Astra 6.3 | Medium | 57 | $1.01 | 2.2 |
| Sol 6.2 | Max | 57 | $1.01 | 12.2 |
| Sol 6.2 | XHigh | 56 | $0.65 | 7.2 |
| Astra 6.3 | High | 61 | $1.95 | 4.1 |
| Astra 6.2 | High | 60 | $2.07 | 8.2 |
| Astra 6.2 | Max | 62 | $4.00 | 17.9 |
| Astra 6.3 | Max | 64 | $6.13 | 12.5 |
| Fable 5.2 | Max | 65 | $26.54 | — |
| Gemini 4 Neon | evaluated top setting | 62 | $6.44 | — |

Astra 6.3 Max is ~77% cheaper than Fable 5.2 Max on this benchmark, with ~6x fewer output tokens. But it costs ~53% **more** per task than 6.2 Astra Max at unchanged list pricing. About $4.28 of 6.3 Max's $6.13 is cache reads/writes; $1.79 is reasoning/answer tokens, per AA. Context management still matters more than visible answer length. Do not generalize a 3x included usage increase into a 3x reduction in API cost.

### Domain results and counterevidence

- AA Terminal-Bench-Science 0.1: 83% vs 78% for 6.2. AA-Briefcase Elo 1755 (+113 versus predecessor). FrontierCode-AA 2.0 model eval 48%, Fable 5.2 49%.
- **Harness matters:** Codex + Astra 6.3 Max scores 55 on AA Coding Agent Index, behind Antigravity CLI + Neon (59) and Claude Code + Fable 5.2 (58). AA-Omniscience hallucination rate 64% vs 59% for 6.2 and Fable 5.2, reflecting more wrong guesses and less abstention in that test, not a universal factual error rate. AutomationBench-AA 76%, down one point versus 6.2; Neon 79%. Use source citations, tests and explicit uncertainty rather than trust alone.
- [Vals AI model evaluation](https://www.vals.ai/models/openai_gpt-6.3-astra), Dec 11, Max: Vals Index v2.3 71.74% (rank 1; $19.70/test); Terminal-Bench 4.1 71.72%; Code Migration v1.1 91.83%; Vibe Code Bench v1.1.1 85.22%; SRE Bench 82.06%. Its [Code Migration table](https://www.vals.ai/benchmarks/code-migration-v1-1) lists $71.86/test and 1h42m for Astra vs $69.19/3h07m Fable; high accuracy does not always mean lower cost. Vals [Vibe Code Bench 1-100 v1.1](https://www.vals.ai/benchmarks/vcb-1-100-v1-1) places Astra 6.3 at 49.28%, below 6.2's 55.16%. Different versions and harnesses must not be collapsed.
- [WebDev Arena](https://arena.ai/leaderboard) identifies Astra 6.3 Max as #1 at retrieval. The separate [creative-writing leaderboard](https://arena.ai/leaderboard/chat/text/creative-writing) did not yet have a 6.3 entry in the retrieved page. **No new human-rated literary score claimed.**

## Provider findings (not independent)

[OpenAI launch](https://openai.com/index/introducing-gpt-6-3-astra/) reports approximately 80% reviewer preference for 6.3 versus 6.2 across 855 website prompts, better project-convention adherence, self-correction, multimodal engineering and audiovisual understanding. Selected customers praise less steering and clearer communication. Persistent mode raises two internal hard research/engineering evaluations, but extra autonomy is not a general capability guarantee. OpenAI acknowledges some increased tendency to overstep requested scope or continue past warnings; legitimate security work can still trigger safeguards. Preserve approvals and read-only or sandbox boundaries as appropriate.

## Community field reports, Dec 11–12

These are self-selected observations, not a representative survey. Threads and commenters are not automatically independent replications.

| First-person source | Observed signal | Limitation |
|---|---|---|
| [r/codex visual-first notes](https://www.reddit.com/r/codex/comments/1yilbbd/first_impressions_of_astra_63/) | Two agents ran ~15 min and reportedly consumed <1% of Pro $100 usage; author provides before/after example of better diagram/layout than 6.2. | One owner/app; no blind rubric; quota display granularity. |
| [r/codex hard engineering](https://www.reddit.com/r/codex/comments/1yiosn4/initial_astra_63_experience/) | Multi-provider heavy user reports 6.3 Max made more progress in ~1h on a difficult inference-engine architecture than Carbon/Fable over three days, consuming ~1% weekly Pro usage. | Progress not independently verified; prior attempts may have supplied useful context. |
| [r/codex repeated allowance measurement](https://www.reddit.com/r/codex/comments/1yj2zmz/astra_63_allowance_measured_its_good_gpt_models/) | Plus account author estimates 3.05x allowance vs earlier 6.2 measurements; reviewer found defects previously missed. | Estimated API-equivalent accounting, not a guaranteed entitlement; speculative plan multipliers excluded. |
| [r/codex overnight usage-log comparison](https://www.reddit.com/r/codex/comments/1yiy5aa/63_astra_seems_to_have_the_promised_3x_limits_vs/) | Pro standard-speed user reports 11.2M → 33.9M total tokens per 1% weekly usage, 21.8K → 77.4K output, 74 → 264 calls; weighted 3.05x, with ~2.9x before and 3.39x after a reset. | Unequal sample (4% old versus 70% new), cached mix and workload confounds, not literal quotas. |
| [r/OpenAI matched visual runs](https://www.reddit.com/r/OpenAI/comments/1yioji0/gpt63_astra_is_a_beast_at_3d_and_costs_nothing_o/) | Three.js planet: High, four fresh runs, 4/4 playable, no JS errors, mean 12 min/$2.99 estimated list cost. Fable mean 27 min/$9.49, two capped; Neon 4/4 mean $2.52. Blender reference reconstruction Low/Medium/High: 3.6/5.9/11.7 min, $0.61/$1.06/$2.67. Author reports repeated visual inspection and correction. | Small private benchmark; different harnesses, no production topology or visual quality guarantee; on three other tasks 6.3 was slower than 6.2 (229s vs 192s). |
| [r/codex Astra vs Sol at Medium](https://www.reddit.com/r/codex/comments/1yj0nph/i_tested_astra_63_vs_sol_62_at_medium_thinking/) | Plus, same 5-minute dashboard prompt, both 13 tasks complete; Astra 97 tests vs Sol 61 and 35.9% fewer uncached input + output tokens, but 4% vs 2% five-hour quota; both 1% weekly. | One run each, rounded counters; test count does not measure test rigor or equivalent acceptance. |
| [r/codex game work](https://www.reddit.com/r/codex/comments/1yiqc5n/63_is_too_good_i_cant_give_it_enough_to_do_to/) | High Fast mode, game mapping/animation/opponent work, 90% remaining after 1.5h. | Promotion, parallel agents, expanding scope; not a matched test. |

**Synthesis:** unusually positive launch sample, particularly quota, frontend/visual quality, debugging/review and 3D workflows. The most defensible consensus is **better mileage versus Astra 6.2**, not cheaper than every worker. Negative evidence is narrower and often benchmark-based: hallucination, scope overreach, cost at Max, mixed relative latency, and a Sol comparison where Astra still burns more quota. One-day hype, reset timing, Fast promotion, prior-task knowledge, tool access and sampling all limit certainty. No credible settled consensus on pure prose/canon retention yet.

## Subscription and Fast mode

[OpenAI's Work/Codex help](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) confirms ~3x **included** 6.3 vs 6.2 usage on the same eligible plan at Standard; purchased credits are unchanged per token. Plus still has limited Astra allocation; exact accepted tasks/window depend on complexity, model, context and effort. The help page also describes **Fast mode at Standard usage rates through Dec 31, 2026**; verify plan/eligibility and remeasure after the offer. This is not a permanent Fast price cut and does not apply to API list billing. Record reset boundaries and unrelated parallel agents before comparing counters. Do not infer absolute token allowance from rounded percentages.

## Persistent mode: distinct workload strategy

[Official API documentation](https://developers.openai.com/api/docs/guides/persistent-reasoning): beta Responses API, 24h deadline, clock tool, no fixed effort; Codex exposes Persistent settings. It allows extended attempts and verification, not guaranteed completion. AA measured 63 vs 64 Max at ~3x cost; its shortened evaluation deadlines do not measure the full 24h ceiling. In Coding Agent Index FrontierCode, Persistent 48 vs fixed Max 45, but Terminal-Bench-Science 79% vs 83%. Use for bounded problems with objective verification (large migration, reproducible build or difficult optimization), separate worktree, explicit action scope, checkpoints, cost/usage observation and cancellation path. Do not use for a routine web edit, open-ended prose or an overnight speculative rewrite. Persistent autonomy does not remove need for independent review.

## Routing implications for owner projects

| Task | Prior / proposed test |
|---|---|
| Keigans Consulting serious engineering / client systems | Astra 6.3 Medium against Sol 6.2 High/XHigh; escalate High on cross-system work. Keep Luna for mechanical, validated work. |
| Keigans website creative direction / visual QA | Astra 6.3 Medium/High as direct challenger to Opus 5.5; compare visual taste, accessibility, mobile behavior, content accuracy, not just browser assertions. |
| Caelmor Blender/Studio/3D / gameplay review | Medium/High, same references and tools; check geometry, mesh topology, UVs, scale, collisions, animation and playtest. Video/audio perception may improve reviewing walkthroughs; visual demos are not proof of clean game assets. |
| Caelmor lore, dialogue, quests | High/Medium independent candidate; AA-PersonalityBench warmth 81st percentile vs 63rd and imagination 83rd vs 59th on 6.2, low slop (9th percentile). These are style proxies only. Keep Opus and Gemini candidates; source-grounded canon/chronology and blind director preference decide. |
| Agentic AI harness | Medium for orchestration, High for system design/independent review, Luna/cheaper workers for bounded execution. Persistent isolated trial only when verification feedback is concrete. |
| Routine transformations/extraction/tests | Lower-cost worker; avoid premium model unless failure cost or quality evidence warrants it. |

**First tests:** (1) matched Sol 6.2 High vs Astra 6.3 Medium/High on a real bounded repo task with independent review and quota logs; (2) Astra 6.3 vs Opus 5.5 on the same website design/Blender task with screenshot and artifact checks; (3) Astra 6.3 vs incumbent on frozen Caelmor canon, separating prose, quest logic and revision fidelity; (4) fixed High vs Persistent on a difficult isolated, objectively graded task. Use existing harness A/B and narrative protocols. Log actual effort, speed, client, tool catalog, cache, accepted tasks, corrections, wall time and quota. No fabricated owner cases.

## Confidence and scope

Official identity/specs/pricing and dated benchmark values: high. Routing prior: medium. Community and creative-writing superiority: low (one day). Recheck after at least two weeks and after Fast promotion. Repo's prior OpenAI coverage ended at Oct 4; this release review includes 6.2 comparisons but is not a comprehensive audit of every intervening release or other providers. Preserve old cases and benchmark versions. Current comparisons and links supersede old routing guidance only where relevant.
