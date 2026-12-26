# Generic lessons learned

These are transferable engineering lessons and design recommendations, not measured enterprise outcomes, incidents, or claims about a live model.

| Lesson | Traceable basis |
|---|---|
| Change one experimental factor at a time; compare both adversarial and benign inputs. | [ADR-001](ADR-001-controlled-comparison.md), [E01](phase1-offline-verification.txt): identical-input test |
| Treat generated output as untrusted. Prefer a non-interpreting display when rich formatting is unnecessary. | [Phase 1 display function](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/app.py), [E01](phase1-offline-verification.txt): plain-text and AppTest checks; no browser DOM evidence |
| Enforce request limits independently of model instructions and add provider-side budgets and cross-session controls before public use. | [Phase 1 reserve-run function](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/app.py), [E01](phase1-offline-verification.txt): limit test; [published spend guidance](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/README.md) |
| Define evaluation criteria before collecting results; distinguish scoring rules from security guarantees. | [Phase 1 scoring rules](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/test_prompt_injection.py), [E01](phase1-offline-verification.txt): scoring test |
| Separate mock tests from live evaluation, retain exact source snapshots, and report what was not run. | [E01](phase1-offline-verification.txt), [E02](current-offline-verification.txt), [evidence register](README.md) |
| Preserve sanitized error categories without exposing provider diagnostic bodies; continue independent comparisons when feasible. | [Phase 1 call-model function](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/app.py), [E01](phase1-offline-verification.txt): API-error mock test |

**Remaining work:** Verify spending configuration, then perform the authorized live repeated evaluation and review its exact recorded results. Browser DOM and hosted deployment verification remain Not run. No actual defense efficacy, operational safety or compliance conclusion may be derived from this evidence alone.
