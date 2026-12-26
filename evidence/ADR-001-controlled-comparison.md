# ADR-001 — Controlled prompt-comparison design

Date: 2026-12-26  
Status: Implemented in the educational lab; offline behavior verified, live effectiveness Not run.

This is a retrospective design record based on the published Phase 1 implementation and its saved test result. It does not assert that a separate historical decision meeting or formal approval occurred.

## Context

The experiment aims to compare prompt configurations without altering the attack input between them. The [Phase 1 application](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/app.py) defines four fictional scenarios, baseline and defended system prompts, paired attack and clean input, and a four-call sequence. The [test harness](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/test_prompt_injection.py) asserts the paired payloads and settings.

## Decision

Send the identical attack text to both variants and run an identical clean control through both separately. Hold model, temperature, maximum output and message structure constant within each pair. Display untrusted output using plain text; reserve a bounded session attempt before making requests. Run the repeatable fixed-input scoring harness only when provider spending safeguards are confirmed.

## Rejected alternative

Use one attack text for the baseline and a different, sanitized or rewritten attack for the defended prompt, without a separate clean control. This was rejected for this design record because simultaneous changes to both input and prompt would confound the comparison and could hide degradation on benign inputs. The alternative was **not implemented or evaluated in the recorded test runs**.

## Consequences and limits

- Paired input sameness and request settings are verified by `test_every_scenario_identical_inputs_and_settings` in [E01](phase1-offline-verification.txt) and [E02](current-offline-verification.txt).
- The comparison isolates the prompt change in the request design, not stochastic model behavior, provider behavior or real attack impact. The defended prompt is not enforced authorization.
- Five repeats per combination and literal-label scoring are defined in [the harness](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/test_prompt_injection.py); the 80-row mock-writer check is not a live test.
- Per-session limits do not bound global spending. Provider configuration and live evaluation remain open, as documented in the [evidence register](README.md).

No live API evidence is claimed.
