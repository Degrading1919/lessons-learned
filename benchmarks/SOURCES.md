# Benchmark and Public-Prior Sources

_Latest focused review: 2026-12-19_

These sources are used only to establish public priors and context. They do not override the project owner's direct evidence.

## December 19, 2026: GPT-6.3 Astra first-week follow-up

See [dated field guide](../research/models/2026-12-19-gpt-6-3-astra-first-week-field-guide.md) for source-level report dates, exact effort, matched/partially matched evidence and limitations.

- **Human preference:** [WebDev Arena](https://arena.ai/leaderboard/code/webdev), [Frontend Arena](https://arena.ai/leaderboard/code/webdev/frontend) (Dec 18); [Creative Writing model entry](https://arena.ai/leaderboard/chat/text/creative-writing/models/gpt-6.3-astra-max-uaqj) (Dec 17). Generated app and text preference, not implementation maintainability/canon fidelity.
- **Real-session benchmark:** [Agent Coding](https://arena.ai/leaderboard/agent/code), [Agent overall](https://arena.ai/leaderboard/agent), [Work](https://arena.ai/leaderboard/agent/work?rankBy=labs) (Dec 18), [Alignment](https://arena.ai/leaderboard/agent/alignment?rankBy=models) (Dec 13 snapshot, preliminary), [methodology](https://arena.ai/blog/introducing-the-agent-arena-index). Random model assignment; Arena traces and normalized signals, not owner/Codex evaluation.
- **LLM-judged fiction:** [Lech Mazur dated panel](https://github.com/lechmazur/writing/blob/main/data/writing_flash1214_20261214/README.md) (Dec 14); matched story briefs, bootstrapped uncertainty; not human preference.
- **Third-party engineering experiments:** [CodeRabbit](https://www.coderabbit.ai/blog/gpt-6-3-astra-code-review) (Dec 11; commercial review pipeline; PR sets/configs differ); [community offline AGENTS.md experiment](https://github.com/kiteretsu903/codex-please-stop-overdefending) (Dec 13; small self-authored single-turn suite, not multi-turn proof).
- **Provider:** [System card, section 4.1](https://deploymentsafety.openai.com/gpt-6-3-astra/model-safety-and-behavior) (launch; mixed alignment eval trends); [Dec 14 release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [shared usage](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits), [current pricing](https://learn.chatgpt.com/docs/pricing), [status history](https://status.openai.com/history) (retrieved Dec 19; changing policy, not independent data).
- **Community / issue evidence:** [PCB comparison](https://www.reddit.com/r/codex/comments/1yj20jj/today_astra_63_did_my_job_i_couldnt_do/), [AtCoder](https://www.reddit.com/r/codex/comments/1yk0ciq/astra_63_medium_vs_gpt62_sol_claude_opus_55_and/), [CAD constraints follow-up](https://www.reddit.com/r/codex/comments/1ykkztu/its_time_to_be_honest_about_astra_63s_weaknesses/), [real-repo outcomes](https://community.openai.com/t/gpt-6-3-astra-on-a-real-software-project/1431006), [Meli retrospective](https://ai.thomasmeli.com/essays/getting-used-to-astra-6-3), [Zvi synthesis](https://thezvi.substack.com/p/almost-everybody-likes-astra-63), [quality drift and rollback correction](https://community.openai.com/t/astra-6-3-quality-drop-a-day-after-launch-and-new-guardrails/1431121), [metering investigation](https://community.openai.com/t/request-for-an-official-status-update-on-gpt-6-3-astra-usage-metering-issues/1435476), [cache incident #69179](https://github.com/openai/codex/issues/69179), [long-context quota logs #69340](https://github.com/openai/codex/issues/69340), [counterexample #69034](https://github.com/openai/codex/issues/69034). Self-reported observations; 8 days since release, provisional. Distinguish task success, scope/quality, cost and causation.

## December 12, 2026: GPT-6.3 Astra launch snapshot

**Provider:** https://openai.com/index/introducing-gpt-6-3-astra/ ; https://developers.openai.com/api/docs/models/gpt-6.3-astra ; https://developers.openai.com/api/docs/guides/persistent-reasoning ; https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex

- Release December 11; model and service specifications, included usage, provider evaluations and acknowledged scope-overreach risk. Fast usage promotion ends December 31; keep API and subscription accounting distinct.

**Independent:** https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence ; https://artificialanalysis.ai/models/gpt-6-3-astra ; https://artificialanalysis.ai/providers/openai/ ; https://www.vals.ai/models/openai_gpt-6.3-astra ; https://www.vals.ai/benchmarks/code-migration-v1-1 ; https://www.vals.ai/benchmarks/vcb-1-100-v1-1 ; https://arena.ai/leaderboard ; https://arena.ai/leaderboard/chat/text/creative-writing

- Dec 11–12 snapshot: AA v5.0.2 effort/cost, personality proxies, regressions, harness-aware coding; Vals coding and science results, including counterexample; WebDev Arena and no retrieved new human literary score. Preserve version and task scope.

**Community:** https://www.reddit.com/r/codex/comments/1yilbbd/first_impressions_of_astra_63/ ; https://www.reddit.com/r/codex/comments/1yiosn4/initial_astra_63_experience/ ; https://www.reddit.com/r/codex/comments/1yj2zmz/astra_63_allowance_measured_its_good_gpt_models/ ; https://www.reddit.com/r/codex/comments/1yiy5aa/63_astra_seems_to_have_the_promised_3x_limits_vs/ ; https://www.reddit.com/r/OpenAI/comments/1yioji0/gpt63_astra_is_a_beast_at_3d_and_costs_nothing_o/ ; https://www.reddit.com/r/codex/comments/1yj0nph/i_tested_astra_63_vs_sol_62_at_medium_thinking/ ; https://www.reddit.com/r/codex/comments/1yiqc5n/63_is_too_good_i_cant_give_it_enough_to_do_to/

- First-day reports of increased allowance, visual work, technical progress, comparison with Sol, 3D reconstruction. Self-reported, small or unmatched workloads, affected by reset and promotion. No representative long-term consensus. [Detailed source-by-source discussion](../research/models/2026-12-12-gpt-6-3-astra-release-baseline.md).

## November 2026: Fable 5.2 and Mythos 5.2

### Official Anthropic launch and model specification

https://www.anthropic.com/claude-fable-and-mythos-5-2

https://platform.claude.com/docs/en/models/fable-5-2/overview

https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2

- **Release:** 2026-11-09
- **Type:** provider documentation / provider self-reported benchmark
- **Why useful:** model identity, 1M context, High default API effort, exact cache/API/fast-mode prices, migration caveats, Anthropic-selected FrontierCode/Science/Research comparisons and intended Opus-vs-Fable roles.
- **Caution:** provider-selected multiagent test setups are not ordinary subscription workloads.

### Independent Fable 5.2 technical and cost index

https://artificialanalysis.ai/models/releases/claude-fable-5-2

https://artificialanalysis.ai/models/claude-fable-5-2

- **Date:** 2026-11-09–11
- **Type:** independent benchmark
- **Why useful:** Intelligence Index v5.0.1 effort curve, very high Max task cost and output tokens, important difference between High and XHigh/Max.
- **Caution:** index version changed from previous v4.3; this is not a direct Fable 5.1 delta.

### Reddit — Fable 5.2 launch experiences

https://www.reddit.com/r/claude/comments/1xskbif/hows_everyone_finding_claude_fable_52_so_far/

https://www.reddit.com/r/ClaudeCode/comments/1xte4kz/fable_52_vs_fable_51_in_cc/

https://www.reddit.com/r/ClaudeAI/comments/1xsv2s0/unconvinced_by_claude_fable_52/

https://www.reddit.com/r/claude/comments/1xsf10k/fable_51_vs_52/

- **Date:** 2026-11-09–11
- **Type:** first-person self-selected community evidence
- **Why useful:** praise for specific difficult-task results alongside usage-limit depletion, compaction problems and conflicting practical-quality experiences.
- **Caution:** only two days of use; do not infer stable quotas or prove model weight change.

### Reddit — creative-writing script benchmark

https://www.reddit.com/r/ClaudeAI/comments/1xsk4qj/claude_fable_52_is_a_big_upgrade_over_51/

https://benchmark.towardsai.com/

- **Date:** 2026-11-10
- **Type:** third-party author-run, multi-judge task-specific benchmark
- **Why useful:** per-effort story/script quality, tone compliance and token/cost comparisons, with an explicit Opus 5.5 cost-efficiency counterexample.
- **Caution:** LLM-judge-sensitive, one non-human TypeSafe typed judge alongside three LLM judges; not blind human Caelmor canon work.

### Fable subscription access / accounting

https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan

https://support.claude.com/en/articles/17506494-claude-fable-5-2-launch-offers

https://x.com/ClaudeDevs/status/2120275296637321476

- **Date:** 2026-11-09–10
- **Type:** official plan guidance / developer-account announcement
- **Why useful:** Fable is pay-as-you-go on Pro outside launch promotion; Max/Ultra Fable share cap; specific reset terms; Anthropic acknowledged correcting some issues that over-consumed usage.
- **Caution:** resets are temporary and distinct from normal quota accounting.

## October 2026 release-update sources

### OpenAI — GPT-6.1 Sol

https://developers.openai.com/api/docs/models/gpt-6.1-sol

https://developers.openai.com/api/docs/changelog

- **Release:** 2026-09-29
- **Type:** provider documentation
- **Why useful:** confirms GPT-6.1 Sol as the current Sol tier, $2/$10 pricing, $0.10 cached input, 1.05M context, tool support, and multi-agent beta.

### Artificial Analysis — GPT-6.1 Sol

https://artificialanalysis.ai/articles/gpt-6-1-sol-replaces-gpt-6-sol-after-just-7-days-with-near-astra-intelligence/

- **Type:** independent benchmark
- **Why useful:** near-Astra intelligence, effort/cost curve, token use, hallucination changes, coding-agent comparisons, and the fact that GPT-6.1 replaced GPT-6 Sol after seven days.

### Reddit — GPT-6.1 Sol field reports

https://www.reddit.com/r/codex/comments/1wu2mnp/gpt_61_is_great_value_but_very_slow_after_10/

https://www.reddit.com/r/codex/comments/1wu4p5x/sol_61_is_very_good_and_consumes_very_little/

https://www.reddit.com/r/codex/comments/1wuatzt/gpt61_sol_feels_unlimited_because_it_runs_at_20/

- **Observed theme:** strong quality/quota-value praise paired with an unusually consistent complaint about very slow generation.
- **Caution:** only days of public history; launch capacity appears to affect latency.

### Anthropic — Claude Sonnet 5.5

https://www.anthropic.com/claude-sonnet-5-5

- **Release:** 2026-09-28
- **Type:** provider documentation
- **Why useful:** confirms current Sonnet tier, same $2/$10 pricing, 30%+ faster provider claim, task positioning, and that Haiku 5.5 is still forthcoming.

### Artificial Analysis — Claude Sonnet 5.5

https://artificialanalysis.ai/articles/claude-sonnet-5-5/

https://artificialanalysis.ai/models/releases/claude-sonnet-5-5

- **Type:** independent benchmark
- **Why useful:** Intelligence Index 56 at Max, exceptional terminal results, and extreme Max token/task cost.

### Reddit — Claude Sonnet 5.5 field reports

https://www.reddit.com/r/ClaudeAI/comments/1wsqp51/sonnet_55_vs_opus_55_vs_sonnet_5_in_claude_code/

https://www.reddit.com/r/ClaudeCode/comments/1wsly42/introducing_claude_sonnet_55_the_second_model_in/

- **Observed theme:** strong worker/implementation reputation and frequent Opus-plans → Sonnet-implements routing.
- **Caution:** less than two weeks of public history.

### Google — Gemini 4 Argon

https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/

- **Release announcement:** 2026-09-30
- **Type:** provider documentation
- **Why useful:** confirms frontier positioning, 1M context, restricted Fairwind rollout, long-horizon coding/cyber focus, and broader access plan.

### Reddit — Gemini 4 Argon access / early impressions

https://www.reddit.com/r/GeminiAI/comments/1wufc6s/gemini_4_argon_release/

https://www.reddit.com/r/GeminiAI/comments/1wut7fb/gemini_4_argon_rolling_out/

https://www.reddit.com/r/Bard/comments/1wuskma/gemini_4_argon_first_impressions/

- **Observed theme:** access frustration dominates; real-user quality consensus is not mature.
- **Caution:** restricted availability makes forum comparison especially weak.

## Coding-agent benchmarks

### Artificial Analysis — Coding Agent Index methodology

https://artificialanalysis.ai/methodology/coding-agents-benchmarking

- **Type:** independent benchmark organization
- **Why useful:** evaluates model + agent harness combinations on long-horizon software engineering, terminal use, and repository Q&A; reports cost, tokens, and wall time.
- **Caution:** benchmark versions change. Preserve the version/date with any numeric claim.

### Artificial Analysis — GPT-5.6 launch analysis

https://artificialanalysis.ai/articles/gpt-5-6-has-landed

- **Date:** 2026-07-09
- **Type:** independent prerelease evaluation
- **Why useful:** historical public prior for Sol, Terra, and Luna near the time of several personal cases.
- **Caution:** uses an older Coding Agent Index version than the current September 2026 index.

### Artificial Analysis — current coding-agent leaderboard

https://artificialanalysis.ai/agents/coding-agents

- **Type:** independent benchmark
- **Why useful:** current comparison across native coding-agent harnesses.

### Artificial Analysis — Claude Code vs Codex

https://artificialanalysis.ai/agents/coding-agents/comparisons/claude-code-vs-codex

- **Type:** independent comparative benchmark
- **Why useful:** explicitly demonstrates that the harness is part of the evaluated system.

## Current OpenAI benchmark and field-guide sources

### Artificial Analysis — GPT-6 Astra release

https://artificialanalysis.ai/models/releases/gpt-6-astra

- **Type:** independent benchmark
- **Why useful:** effort-by-effort intelligence, speed and cost; exposes Astra's diminishing returns from High to Max.

### Artificial Analysis — GPT-6 Sol release

https://artificialanalysis.ai/models/releases/gpt-6-sol

- **Type:** independent benchmark
- **Why useful:** effort-by-effort intelligence and task-cost baseline for the new Sol tier.

### Artificial Analysis — GPT-6 Luna release

https://artificialanalysis.ai/models/releases/gpt-6-luna

- **Type:** independent benchmark
- **Why useful:** effort-by-effort intelligence and task-cost baseline for the high-volume tier.

### Artificial Analysis — GPT-6 Sol/Luna vs GPT-5.6

https://artificialanalysis.ai/articles/gpt-6-sol-and-luna-push-the-cost-efficiency-frontier

- **Date:** 2026-09-22
- **Type:** independent benchmark analysis
- **Why useful:** shows that lower GPT-6 task cost is primarily price-driven; both new models used slightly more output tokens than their predecessors. Also records coding-agent gains/regressions, hallucination behavior, and knowledge-work regressions.

### OpenAI — GPT-6 model catalog

https://developers.openai.com/api/docs/models

- **Type:** provider documentation
- **Why useful:** current flagship routing, exact model IDs, prices, context, reasoning options, and tools.

### OpenAI — GPT-6 Sol and Luna launch

https://openai.com/index/introducing-gpt-6-sol-and-luna/

- **Date:** 2026-09-22
- **Type:** provider self-report
- **Why useful:** launch pricing, official role split, provider coding/computer-use evaluations, availability, and caching changes.
- **Caution:** provider evaluation claims remain provider self-reports.

### OpenAI — GPT-6 caching

https://openai.com/index/better-prompt-caching-for-gpt-6/

- **Type:** provider engineering documentation
- **Why useful:** explains why persistent-agent context economics can differ from raw input-token totals.

### Reddit — GPT-6 Astra quota and role fit

https://www.reddit.com/r/ChatGPTPro/comments/1w8rqbt/gpt6_astra_usage/

https://www.reddit.com/r/ChatGPTPro/comments/1w9isu9/gpt6_astra_is_not_a_model_for_plus_users/

https://www.reddit.com/r/ChatGPTPro/comments/1wbs9cq/what_is_everyones_opinion_on_chatgpt6_astra_so_far/

- **Observed theme:** powerful end-to-end/research model with exceptionally strong quota-burn complaints.
- **Caution:** self-selected subscription users.

### Reddit — GPT-6 Sol early field reports

https://www.reddit.com/r/codex/comments/1wnto0j/sol_6_is_a_slop_fest/

https://www.reddit.com/r/codex/comments/1woiw95/something_is_wrong_with_gpt_6_sol/

https://www.reddit.com/r/codex/comments/1woa9fk/codex_usage_feels_brutally_much_better/

https://www.reddit.com/r/codex/comments/1woc006/new_model_drops_users_declare_it_sucks_within_37/

- **Observed theme:** major usage/value enthusiasm coexists with unusually strong early complaints about coding consistency and under-execution.
- **Caution:** only about two days of public history; launch-day backlash/honeymoon effects are substantial.

### Reddit — GPT-6 Luna early field reports

https://www.reddit.com/r/codex/comments/1wo11fj/gpt6_luna_review_after_3_hours_coding_on_a_big/

https://www.reddit.com/r/codex/comments/1wnmhnq/gpt56_luna_fans_how_does_gpt6_luna_feel_so_far/

https://www.reddit.com/r/codex/comments/1wox48m/luna_6_vs_luna_56/

- **Observed theme:** strongest enthusiasm is for bulk-worker economics; instruction-following and coding-quality reports are mixed.
- **Caution:** only about two days of public history.

### Reddit Devvit — r/codex Dexter

https://developers.reddit.com/apps/dexterthebot

- **Type:** concrete public application
- **Why useful:** GPT-6 Luna High is used for structured moderation decisions, with Luna also used for OCR/image description and human-review fallback.

## Current Anthropic benchmark and field-guide sources

### Artificial Analysis — Claude Opus 5.5 release

https://artificialanalysis.ai/models/releases/claude-opus-5-5

- **Date:** 2026-09-22
- **Type:** independent benchmark
- **Why useful:** effort-by-effort intelligence/task-cost curve; current frontier benchmark position; coding, automation, knowledge-work and token-use evidence.
- **Caution:** human evidence is still launch-week evidence.

### Artificial Analysis — Claude Fable 5.1 release

https://artificialanalysis.ai/models/releases/claude-fable-5-1

- **Type:** independent benchmark
- **Why useful:** exposes Fable's effort curve and the XHigh-vs-Max diminishing-return result.
- **Caution:** evaluated with Anthropic's default production fallback; not a perfectly isolated base-model measurement.

### Artificial Analysis — Claude Sonnet 5 release

https://artificialanalysis.ai/models/releases/claude-sonnet-5

- **Type:** independent benchmark
- **Why useful:** documents Sonnet's large token/task-cost growth with effort.

### Artificial Analysis — Claude Opus 5 release

https://artificialanalysis.ai/models/releases/claude-opus-5

- **Type:** independent benchmark
- **Why useful:** useful benchmark counterpoint to unusually negative real-user sentiment.

### Artificial Analysis — Claude Haiku 4.5

https://artificialanalysis.ai/models/claude-4-5-haiku-reasoning

- **Type:** independent benchmark
- **Why useful:** current cheap-tier capability/speed/cost baseline.

### Artificial Analysis — Claude Opus 4.8

https://artificialanalysis.ai/models/claude-opus-4-8

- **Type:** independent historical/current-performance reference
- **Why useful:** documents the older model's benchmark/cost profile while community and owner evidence preserve its behavioral value.

### Anthropic — Claude Opus 5.5

https://www.anthropic.com/claude-opus-5-5

- **Date:** 2026-09-22
- **Type:** provider self-report
- **Why useful:** price cuts, cache economics, communication goals, availability, and upcoming Sonnet/Haiku 5.5.
- **Caution:** provider benchmark claims remain provider self-reports.

### Anthropic — Claude Fable 5.1 / Mythos 5.1

https://www.anthropic.com/claude-fable-and-mythos-5-1

https://www.anthropic.com/claude/fable

- **Type:** provider documentation
- **Why useful:** pricing, cache discounts, access model, and trusted-access distinction.

### Anthropic — Claude Sonnet 5

https://www.anthropic.com/news/claude-sonnet-5

- **Type:** provider documentation
- **Why useful:** current permanent $2/$10 pricing, tokenizer caveat, and agentic positioning.

### Anthropic — Claude Opus 4.8

https://www.anthropic.com/news/claude-opus-4-8

- **Type:** provider documentation
- **Why useful:** price/context and intended agentic-collaboration behavior.

### Anthropic — model deprecations/status

https://docs.anthropic.com/en/docs/about-claude/model-deprecations

- **Type:** provider documentation
- **Why useful:** distinguishes active legacy models from retired models.

### Reddit — Opus 5.5 launch field reports

https://www.reddit.com/r/ClaudeAI/comments/1wnil7n/opus_55_in_claude_code_is_crazy_fast_especially/

https://www.reddit.com/r/Anthropic/comments/1wnl3k8/opus_55_first_impressions/

https://www.reddit.com/r/ClaudeAI/comments/1wo9lbs/opus_55_is_the_new_46/

- **Observed theme:** unusually positive speed, communication, UI/debugging and coding signal.
- **Caution:** only about two days of public use; honeymoon bias is substantial.

### Reddit — Fable 5.1 field reports

https://www.reddit.com/r/ClaudeAI/comments/1w5ai3j/fable_51_is_insane_and_it_burned_usage_which_is/

https://www.reddit.com/r/ClaudeAI/comments/1w5pnji/fable_5_vs_fable_51_across_22022_of_my_own_api/

- **Observed theme:** very strong capability/planning praise paired with severe quota complaints; cache discounts can reduce API dollars despite higher token counts.

### Reddit — Opus 5 sustained criticism

https://www.reddit.com/r/ClaudeCode/comments/1vbu4a7/opus_5_unreadable_jargon/

https://www.reddit.com/r/ClaudeCode/comments/1vwec8t/im_done_with_opus_5/

https://www.reddit.com/r/ClaudeCode/comments/1va445h/opus_5_feedback_megathread/

- **Observed theme:** mature complaints about verbosity, jargon, context drift, overreach and correction burden.
- **Caution:** negative-selection bias exists, but the theme persists across weeks and multiple high-engagement threads.

### Reddit — Sonnet 5 token economics

https://www.reddit.com/r/ClaudeAI/comments/1ukoszu/sonnet_5_is_a_token_monster/

https://www.reddit.com/r/ClaudeAI/comments/1uk0p07/opus_45_46_48_and_sonnet_5_token_data/

https://www.reddit.com/r/ClaudeAI/comments/1ukyy54/is_claude_sonnet_5_actually_worth_using_where_ive/

- **Observed theme:** good thoroughness and agentic work, but high/max effort can erase the apparent mid-tier price advantage.

### Reddit — Haiku 4.5 / mixed-tier workflows

https://www.reddit.com/r/ClaudeCode/comments/1r84b60/haiku_for_search_review_tasks/

https://www.reddit.com/r/ClaudeAI/comments/1oca664/haiku_45_is_really_really_good/

- **Observed theme:** useful search/read/classify/explore worker; users escalate to stronger models for reasoning/synthesis.

## Harness efficiency sources

### OpenAI — prompt caching

https://developers.openai.com/api/docs/guides/prompt-caching

- **Type:** provider engineering documentation
- **Why useful:** exact-prefix caching, cache-affecting settings, tool-schema stability, compaction effects, and cached-input economics.

### OpenAI — Agents API observability

https://developers.openai.com/api/docs/guides/agents-api/observability

- **Type:** provider engineering documentation
- **Why useful:** explicitly requires counting root-agent, subagent, retry, tool and cached-input usage.

### OpenAI — tool search

https://developers.openai.com/api/docs/guides/tools-tool-search

- **Type:** provider engineering documentation
- **Why useful:** deferred tool discovery and cache-preserving tool loading.

### OpenAI Developer Community — Codex Desktop vs CLI context comparison

https://community.openai.com/t/how-are-people-managing-context-in-codex/1393098

- **Date:** 2026-09-13 controlled sample
- **Type:** community experiment
- **Observed result:** Desktop reported roughly 8k–10k more startup context tokens than CLI across Astra, Sol, and Luna.
- **Caution:** three readings per model/surface; percentage-display discrepancy; not a billing measurement.

### Anthropic — optimizing for cost and intelligence

https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence

- **Type:** provider engineering research
- **Why useful:** quadratic uncached agent-loop growth, real cache-read distributions, 2.7–5.3x caching savings, tool-schema cost, effort/retry strategies, and completed-task economics.

### Anthropic — Economic Index: Cadences

https://www.anthropic.com/research/economic-index-june-2026-report

- **Type:** provider usage research
- **Why useful:** same-model Claude Code sessions are more autonomous than Chat/Cowork; autonomy and token usage correlate.

### Anthropic — Claude Code cache postmortem

https://www.anthropic.com/engineering/april-23-postmortem

- **Type:** provider incident analysis
- **Why useful:** demonstrates that harness cache/context behavior can look like model degradation while the underlying API remains unaffected.

### Cline — task management and context

https://docs.cline.bot/core-workflows/task-management

- **Type:** harness documentation
- **Why useful:** documents context accumulation, auto-compaction, task boundaries, cost tracking, and .clineignore.

### Cline — cache-control/provider-route issue

https://github.com/cline/cline/issues/13667

https://github.com/cline/cline/issues/12913

https://github.com/cline/cline/issues/14328

- **Type:** implementation issue evidence
- **Why useful:** demonstrates route-specific failures where prompt caching or compaction broke and token cost exploded.
- **Caution:** bugs are version/route specific, not universal Cline behavior.

### OpenCode — providers and compaction

https://opencode.ai/docs/providers

https://opencode.ai/v2/docs/compaction

- **Type:** harness documentation
- **Why useful:** ChatGPT subscription connector, Anthropic consumer-subscription prohibition, API/local providers, and context compaction behavior.

### Cursor — models, pricing, usage

https://cursor.com/docs/models-and-pricing

https://prod.cursor.com/help/models-and-usage/usage-limits

https://prod.cursor.com/help/models-and-usage/api-keys

- **Type:** harness/provider documentation
- **Why useful:** distinguishes Cursor's monthly usage pools, third-party API-price accounting, BYOK, and first-party models.

## Provider sources

### OpenAI — GPT-5.6

https://openai.com/index/gpt-5-6/

- **Type:** provider self-report
- **Why useful:** launch-era model/eval claims, pricing, and model-family positioning.
- **Caution:** do not present provider benchmark claims as independent validation.

### OpenAI — Harness engineering

https://openai.com/index/harness-engineering/

- **Type:** provider engineering report
- **Why useful:** repository-native agent workflow; explicitly argues for a short AGENTS.md as a map and structured repository documentation as the system of record.

### OpenAI — How OpenAI uses Codex

https://openai.com/business/guides-and-resources/how-openai-uses-codex/

- **Type:** provider workflow guidance
- **Why useful:** task shaping, AGENTS.md, development environment, and verification practices.

### Anthropic — Effective context engineering for AI agents

https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

- **Type:** provider engineering guidance
- **Why useful:** just-in-time context retrieval, Claude Code environment navigation, and autonomy/task-shape guidance.

### Anthropic — Claude Code Foundations

https://www.anthropic.com/webinars/claude-code-foundations

- **Type:** provider workflow guidance
- **Why useful:** CLAUDE.md, MCP, subagents, and model-role routing.

### Anthropic — Claude Opus 5

https://www.anthropic.com/news/claude-opus-5

- **Date:** 2026-07-24
- **Type:** provider self-report
- **Why useful:** documents the generational change from Opus 4.8 and demonstrates why historical model labels must not be treated as current rankings.

## Tripo

### Tripo — text-to-3D developer documentation

https://developers.tripo3d.ai/en/docs/generation-text-to-model/standard

- **Type:** official product documentation
- **Why useful:** current face limits, quad output, smart-low-poly behavior, output orientation, and generation constraints.

### Tripo — retopology

https://developers.tripo3d.ai/en/docs/mesh-decimate

- **Type:** official product documentation
- **Why useful:** current automated retopology capabilities.

### Tripo — game-production pipeline

https://www.tripo3d.ai/blog/ai-3d-asset-pipeline-for-game-studios

- **Type:** provider production guidance / marketing
- **Why useful:** even Tripo's own production guidance treats generation as one stage in a pipeline with cleanup, QA, and engine validation.
- **Caution:** marketing claims require independent project validation.

## Community-sentiment examples

Community sources are used only to identify recurring workflow complaints or praise.

### GPT-5.6 quota/quality discussion

https://www.reddit.com/r/codex/comments/1v5norf/gpt56_in_codex_may_have_the_same_token_pricing/

https://www.reddit.com/r/codex/comments/1uue8ad/so_what_do_we_think_of_gpt_56/

- **Observed theme:** strong results paired with frequent complaints about quota consumption.
- **Caution:** anecdotal, self-selected users.

### Terra cautionary report

https://www.reddit.com/r/codex/comments/1ut3u5l/very_bad_first_experience_with_gpt_56_terra/

- **Observed theme:** individual reports include serious implementation mistakes.
- **Caution:** one anecdote; do not generalize.

### Tripo production/cleanup discussion

https://www.reddit.com/r/Tripo_ai/comments/1win6lm/tried_a_full_ai_3d_workflow_from_high_poly_to/

https://www.reddit.com/r/TopologyAI/comments/1vulukn/tripo_p20_is_so_insanely_op_that_it_blew_my_mind/

- **Observed theme:** topology quality has improved, but cleanup/production review remains normal.
- **Caution:** community showcases are not controlled benchmarks.

## Use rule

When a future agent writes a public-prior comparison:

1. record the exact source;
2. record date/version;
3. label provider self-report vs independent benchmark vs community anecdote;
4. compare only sufficiently similar model/harness/task conditions;
5. state whether the personal case confirms, contradicts, adds operational nuance, or is not comparable.


## November 2026 creative writing / Caelmor narrative baseline

**Snapshot taken 2026-11-01. Public priors only; no owner-run Caelmor comparison yet.** See [full creative baseline](../research/writing/2026-11-01-caelmor-creative-writing-model-baseline.md).

- [Arena Creative Writing category](https://arena.ai/leaderboard/chat/text/creative-writing) — **human blind pairwise preferences**, snapshot 2026-10-27. Exact model and effort; confidence intervals and per-model vote counts. Does not test canonical world documents.
- [Lech Mazur creative short-story benchmark](https://github.com/lechmazur/writing) — matched 10-element short briefs; LLM pairwise judging, bootstrap intervals, order reversal; retrieved 2026-11-01. Not a human preference study.
- [EQ-Bench Creative Writing v3](https://eqbench.com/creative_writing.html) and [methodology](https://eqbench.com/about.html) — LLM-judged rubric/pairwise ranking; as of 2026-10-25 judge updates, potential self/style/length biases. Do not conflate with human Arena.
- [EQ-Bench Longform Writing](https://eqbench.com/creative_writing_longform.html) — eight-turn plan/revise/story task, LLM-judged, useful but not canonical lore fidelity.
- [Astra writing report](https://www.reddit.com/r/WritingWithAI/comments/1wbfc18/chatgpt6_astra_high_on_creative_writing/) — first-person positive report, 2026-09-09.
- [Opus 5.5 story continuity report](https://www.reddit.com/r/ClaudeAIJailbreak/comments/1wnmbfx/opus_55_writing_is_peak_surpassing_46/) — early positive field report, 2026-09-22.
- [Opus 5.5 style rules and lore constraints discussion](https://www.reddit.com/r/claudexplorers/comments/1wxhppk/it_just_occurred_to_me_that_opus_55_actually/) — positive original report and Fable 5.1 counterexample, 2026-10-04.
- [Fable 5.1 contrasted writing/editing reports](https://www.reddit.com/r/ClaudeAI/comments/1w6gtgx/fable_vs_fable_51_for_creative_writing/) — mutually contradictory individual experiences, 2026-09-03.
- [Sonnet 5.5 scene-logic criticism](https://www.reddit.com/r/claudexplorers/comments/1x67arn/sonnet_55s_writing/) — negative human report plus disagreement, 2026-10-15.
- [Opus 5.5 Hacker News discussion](https://news.ycombinator.com/item?id=49803892) — community writing/style opinions and disagreement; anecdotal.
