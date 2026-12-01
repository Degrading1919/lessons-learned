# Case: Contract-guided static website assembly

- **Date:** 2026-11-30
- **Model and harness:** Codex with `gpt-6-luna` Medium for two assembly runs and `gpt-6-luna` High for one component implementation.
- **Evidence:** Level B. The generated artifacts and review are available to authorized collaborators in a private repository. No owner acceptance or usage reading was recorded.

## Assembly comparison

Two isolated sessions received the same fictional service-business brief. A single page needed three service paths, three onboarding steps, two FAQs, a direct email action, keyboard access, and 320–1440 CSS pixel layouts. The assisted session could read a versioned schema, component registry and example specs. The unassisted session was asked to produce self-contained HTML and CSS without the toolkit. Both could use the same Codex harness. The authoring and validation entry points differed by design.

The assisted agent wrote a 5,313-byte specification. It encountered one rejection because the selected email query and navigation target fell outside the contract. It corrected both on the second validation. The unassisted agent wrote a 12,717-byte standalone page and passed its structural checks. The integrator opened both outputs in Windows Chromium and ran the same checks at 320, 390 and 1440 CSS pixels.

Both had one H1, working fragment targets, no horizontal overflow and a keyboard-operable first disclosure. The assisted output had zero axe violations in the sampled states. The unassisted output had one finding across all three widths because the brand link's accessible name differed from its visible label. Its tailored copy and smaller shipped text payload were advantages. The assisted approach shipped shared CSS alongside the generated HTML and used less authored source.

## Delegated implementation

A High-effort worker implemented the directory, disclosure and contact sections under a prewritten interface while the lead built different sections and the shell. Initial browser review found duplicate contact copy and shared-selector effects. The lead repaired both. This records a real integration cost. It is not a matched comparison of authoring speed.

## Interpretation

One pair suggests a versioned contract can reduce how much routine site code an assembly agent needs to write and inherit pretested behavior. It still needs clear error messages, an integration review and a browser pass. The comparison does not establish a typical speedup, a universal model ranking or lower overall cost. Agent-reported elapsed estimates were collected on different bases. Token use, API spend, subscription usage, and human review time were unavailable. The owner requested limited illustrative imagery during the implementation but did not rank the comparison outputs.
