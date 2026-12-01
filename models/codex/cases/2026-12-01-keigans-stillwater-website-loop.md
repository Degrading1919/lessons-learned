# Case: Keigans Stillwater website — written creative transfer needed a correction and acceptance loop

- **Development:** 2026-12-01; repository records use UTC where timestamps are available.
- **Project/artifact:** [Keigans Consulting PR #4](https://github.com/Degrading1919/keigans-consulting/pull/4), merged as [3512d2b](https://github.com/Degrading1919/keigans-consulting/commit/3512d2bc97ef79362f3e5f5960ad2c55926326ad). The fictional Stillwater Outdoor Living site remains an experimental local static implementation; merge is repository integration, not client or production acceptance.
- **Observed model labels:** Opus led creative direction and later supplied an independent review; the experiment README identifies **GPT-6 Luna Medium** as the initial implementation model. Exact Opus release/effort and the implementation harness were not preserved. The repository does not independently identify the corrective pass model; assigning that future role to Luna is the owner's requested method, not an extra observed model call.
- **Task categories:** website creative direction, specification handoff, static-site implementation, review, responsive/accessibility verification, corrective implementation.
- **Evidence:** **B.** Concrete creative spec and implementation, independent review, correction, screenshots and a repeatable browser suite exist. The full original prompts and final owner acceptance are absent, so the chain cannot support a strong output-preference or cost conclusion.

## Objective and context

The experiment asked whether a higher-level creative direction could transfer to a lower-cost implementation model through a durable written specification. Stillwater is fictional. The handoff includes the audience, design system, page/route scope, art direction, interaction requirements, explicit fictional claims, and an 11-item visual/functional acceptance matrix. The team preserved the source spec and composition study while implementation happened in a separate site directory.

Sources: [creative specification](https://github.com/Degrading1919/keigans-consulting/blob/3512d2bc97ef79362f3e5f5960ad2c55926326ad/experiments/creative-direction-transfer/stillwater-outdoor-living/SPEC.md), [experiment README and model description](https://github.com/Degrading1919/keigans-consulting/blob/3512d2bc97ef79362f3e5f5960ad2c55926326ad/experiments/creative-direction-transfer/stillwater-outdoor-living/README.md), and the preserved [implementation studies](https://github.com/Degrading1919/keigans-consulting/tree/3512d2bc97ef79362f3e5f5960ad2c55926326ad/experiments/creative-direction-transfer/stillwater-outdoor-living/studies).

## What happened

| Stage | Artifact and verification | What it establishes |
|---|---|---|
| Creative direction | [Opus handoff and review](https://github.com/Degrading1919/keigans-consulting/tree/3512d2bc97ef79362f3e5f5960ad2c55926326ad/experiments/creative-direction-transfer/stillwater-outdoor-living); independent review commit [`6ded3b9`](https://github.com/Degrading1919/keigans-consulting/commit/6ded3b9c85ceb5564a34811ebd753c8903c8cf90) | A written spec and reference studies gave the implementer a stable target. Exact Opus version, effort, and original prompt are unavailable. |
| Initial implementation | [GPT-6 Luna Medium site](https://github.com/Degrading1919/keigans-consulting/tree/754bcaca/experiments/creative-direction-transfer/stillwater-outdoor-living/site) | Seven content routes plus the not-found page were implemented as static HTML/CSS/JS and local assets. The work stayed a local experiment with no real form endpoint. |
| Independent review and correction | Review findings in [REVIEW.md](https://github.com/Degrading1919/keigans-consulting/blob/3512d2bc97ef79362f3e5f5960ad2c55926326ad/experiments/creative-direction-transfer/stillwater-outdoor-living/review/REVIEW.md); corrective commit [`3b20bb8`](https://github.com/Degrading1919/keigans-consulting/commit/3b20bb8c) | The reviewer identified six concrete gaps: clipped/undersized plan sheet, colliding inline SVG IDs, JavaScript-dependent shared chrome, weak day-state fixture hierarchy, non-alternating service imagery, and unsupported Lighthouse status. The recorded correction addressed them without changing the source spec or studies. The correction model is not labeled in the repository. |
| Regression verification | [Test record and captures](https://github.com/Degrading1919/keigans-consulting/blob/3512d2bc97ef79362f3e5f5960ad2c55926326ad/experiments/creative-direction-transfer/stillwater-outdoor-living/screenshots/TEST-RESULTS.md) | Latest recorded run: 205 Playwright assertions, 8 routes, 5 widths (320, 390, 768, 1024, 1440), zero horizontal overflow, and zero moderate-or-higher axe findings on 7 primary routes. Chromium only. |
| Human acceptance | Not recorded | The acceptance table is a specification-based review and does not establish owner/client acceptance. No site was selected, published, or connected to real inquiry handling. |

The six review findings show that an explicit spec and broad automated tests did not prevent all visible implementation gaps. Independent comparison against the same creative intent contributed corrections, after which the full suite was rerun. This is evidence for the value of a separate review/correction loop in this case, not proof that a particular model is generally superior at review.

## Resource accounting

| Measure | Observed value |
|---|---|
| Browser assertions | 205 passing assertions in the recorded Stillwater run; verification count, not model usage |
| Model tokens / subscription quota | Unavailable |
| API billing / model cost | Unavailable; no estimate made |
| Active human attention | Unavailable |
| Agent execution time | Unavailable |
| Elapsed task time | Unavailable |

The case contains no matched model/harness comparison. It does not show that Opus → Luna saved money or time. These measurements are unavailable rather than zero.

## Supported lesson and routing

For a similarly bounded static marketing site, a durable creative brief can let a medium-effort implementation model work from explicit page, visual, behavior, and acceptance requirements. In this project the brief transferred enough direction to produce a complete experimental site, while a separate reviewer still found six fixes. A sound provisional method is:

1. Opus leads creative direction and produces a source-linked, testable handoff.
2. A human confirms business facts and implementation scope.
3. GPT-6 Luna Medium implements the bounded work against the handoff.
4. A separate review context checks rendered pages against the same criteria; Luna handles accepted corrections as the owner's requested route.
5. The full regression suite is rerun, then a human accepts or rejects the exact revision before production use.

The owner requested this sequence for future website work. That is a process preference and a provisional routing decision, not evidence that the Stillwater site passed step 5. The evidence supports a role-specific pilot; it does not support universal model rankings, cost claims, final visual approval, production readiness, accessibility certification, or real-client validation.

The Keigans implementation method is in the [website production playbook](https://github.com/Degrading1919/keigans-consulting/blob/3512d2bc97ef79362f3e5f5960ad2c55926326ad/playbooks/website-development/creative-handoff-production.md). Its dated decision records trade-offs and revisit triggers.

## Remaining evidence gaps

- Original creative and implementation prompts, exact Opus version/effort, and implementation harness.
- Model identity for the corrective pass.
- Owner or client acceptance of the final visual/content/interaction result.
- Real-device assistive-technology review, production host behavior, real inquiry delivery, performance/Lighthouse evidence, approved photography, and real visitor response.
- Separate measurement of model usage, execution, active human work, and elapsed time; no matched alternative.
