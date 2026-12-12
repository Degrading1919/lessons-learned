# Codex

## Observed strengths

Across the current projects, Codex has been strongest when given:

- an authoritative repository
- durable `AGENTS.md` / project rules
- a coherent end goal
- permission to inspect, implement, test, and correct without artificial owner checkpoints
- explicit hard boundaries rather than step-by-step implementation instructions
- a real verification surface: tests, build, app runtime, or playtest

## Model/effort observations

These are personal project observations, not universal rankings.

### GPT-5.6 Sol Max

The strongest current end-to-end success is Agentic AI on September 22, 2026.

After the task was rewritten from a narrow shell/scaffold into a mission-oriented end-to-end MVP, one Sol Max run created the local-first orchestration MVP. The user reported being highly impressed and noted that the run used about 92% of one five-hour usage window.

This is strong evidence that a capable model can use almost an entire long context window productively when the repository already defines the product and the prompt does not force artificial pauses.

### GPT-5.6 Terra High

Adventurer's Rise provided a strong cost/quality signal.

The user explicitly praised Terra High's output cost versus accuracy/content creation. PR #3 added the Skill/XP foundation and passed 23 existing checks plus 8 focused checks. Terra also handled multiple subsequent bounded foundations well.

A later run exhausted available usage while repairing PR #10, showing that even a strong value model still needs quota-aware task sizing.

### Astra Low

Margins PR #42 is the counterexample to "use the biggest/longest agent run for everything."

The user reported that an Astra Low end-to-end task consumed roughly 12 hours across three five-hour windows. Later, Astra was more attractive as a reviewer/orchestrator: it caught architectural issues while consuming substantially less quota.

**Lesson:** use high-cost, long-running agents where their additional integration ability is actually the bottleneck. Reviewer/orchestrator roles can produce better value than asking the same model to own an enormous implementation.

## Prompting pattern that currently wins

When the repository is mature:

1. state the mission
2. name the source of truth
3. give hard architectural/product guardrails
4. identify useful reference implementations
5. explicitly authorize routine engineering judgment
6. prohibit artificial stop-and-confirm loops
7. define what "done" must prove
8. begin

Avoid copying the entire specification into the prompt.

The Modular CRM repository permanently adopted this after the Agentic AI result.

## Verification lessons

### Contract-guided website assembly — 2026-11-30

[The bounded assembly case](cases/2026-11-30-web-toolkit-assembly.md) compares two GPT-6 Luna Medium runs on one service-site brief. The schema-assisted run inherited reusable browser behavior and authored less source. It required a validation correction. The from-scratch output was smaller in the browser and had one accessible-name defect. The comparison supports testing the workflow on additional briefs before drawing cost or routing conclusions.

### Keigans Stillwater website transfer — 2026-12-01

The [level-B case](cases/2026-12-01-keigans-stillwater-website-loop.md) records an Opus creative handoff, GPT-6 Luna Medium implementation, six independent review findings, a corrective pass whose model label is unavailable, and 205 passing browser assertions. The site has no recorded human acceptance. Treat the staged route as provisional and do not claim cost savings from this single run.

### Caelmor procedural architecture — 2026-11-02–03

[PR #85 retrospective](cases/2026-11-02-caelmor-procedural-architecture.md) documents `gpt-6.1-sol` High with 15 actual `gpt-6-luna` High worker sessions. Bounded geometry/backend/tests/research were delegable, but roof/frame collisions, regional sameness and weak wealth readability required integration review, real renders and owner correction. Technical matrices and geometry hashes did not establish artistic acceptance.

The recovered logs include a usage-limit termination and extensive cached/repeated context; they do **not** establish API cost or a matched model-efficiency winner. Use the [reusable procedural asset baseline](../../research/procedural-assets/PROCEDURAL_ASSET_BASELINE.md) for adaptive geometry/Blender/render/human gates and controlled routing experiments. Historical observations above retain their original model labels.

Codex output must be judged by what survived:

- tests
- builds
- code review
- runtime integration
- playtesting
- later feature composition

Margins PR #42 is especially important: substantial automated verification existed, yet owner playtesting still surfaced zero-sale deadlocks, closing/customer lifecycle issues, developer-facing setup UX, prompt verbosity, checkout problems, and unsaved-progress concerns.

**Lesson:** green tests are necessary evidence, not product acceptance.


### Caelmor procedural materials — 2026-11-14

[Brookoak construction-first bake case](cases/2026-11-14-caelmor-brookoak-material-bake.md) records a distinct **owner-preferred material result**, not a model comparison. Repeated graph-only height/grain refinements passed technical checks but failed the desired timber-construction read. The owner’s reference-led questions forced a correction in the working hypothesis; a later solo Sol pass modeled individual shingles in Blender and baked the assembled source, producing the first output the owner called “much better.” The exact Sol release and task-attributable cost are unverified; production art and Unity gates remain open. See the [transferable procedural-material protocol](../../research/procedural-assets/CONSTRUCTION_FIRST_PBR_MATERIALS.md).

## Current public model prior — 2026-09-24

The owner-observed cases above remain the primary evidence for this repository.

For the newly released GPT-6 family and current OpenAI model economics, use the [2026-09-24 OpenAI model field guide](../../research/openai/2026-09-24-reddit-field-guide.md) as a **public prior only**.

The current research hypothesis is:

- Astra for scarce architectural/integration judgment;
- GPT-6 Sol Medium/High as the serious-work candidate, pending personal validation;
- GPT-6 Luna High/XHigh for bounded bulk execution with cheap verification;
- GPT-5.6 Sol and Terra retained as behavioral fallbacks until matched tests justify replacing them.

Do not rewrite historical GPT-5.6 cases as GPT-6 conclusions.


## Public-prior update — 2026-10-04

GPT-6.1 Sol superseded GPT-6 Sol on September 29.

Current public hypothesis:

- Astra Medium/High for the hardest architecture/judgment;
- GPT-6.1 Sol High/XHigh for serious daily engineering;
- GPT-6 Luna High/XHigh for bounded worker tasks.

GPT-6.1 Sol's main public tradeoff is unusual: very strong work-per-quota but poor wall-clock speed. This should be measured as a separate resource rather than interpreted as free efficiency.

See [2026-10-04 model release update](../../research/models/2026-10-04-new-model-release-update.md).

Historical GPT-5.6 cases remain owner evidence and must not be relabeled.


## GPT-6.3 Astra public prior — December 12, 2026

[Release baseline](../../research/models/2026-12-12-gpt-6-3-astra-release-baseline.md): Astra Medium/High is now a plausible serious daily engineering and review candidate rather than scarce-only escalation, owing to improved task efficiency and 3x included usage versus 6.2. Sol 6.2 remains a routine-work comparator and Luna a bounded worker. Test the same task and repo commit; log effort, CLI version, speed mode, tools, subagents, cost/quota and accepted quality. Fast usage promotion ends Dec 31. Persistent mode is distinct from fixed effort; use isolated worktree, bounded authority and objective verification. Preserve all historical owner evidence.
