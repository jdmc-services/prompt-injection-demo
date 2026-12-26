# Evidence register

**Scope:** Independent synthetic educational lab. No real employer, client, patient or student data; no operational actions or clinical decisions. See the [published scope and safety disclosures](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/README.md).

The evidence is limited to **offline software checks using synthetic test doubles**. A test passing is not evidence that a live LLM resists prompt injection. The words vulnerable and defended designate prompt configurations, not verified security outcomes.

## Recorded runs

| Record | UTC date | Source snapshot | Result |
|---|---|---|---|
| E01 — [Original Phase 1 verification](phase1-offline-verification.txt) | 2026-12-26 20:08:21 | [Phase 1 commit](https://github.com/jdmc-services/prompt-injection-demo/commit/da7b8595843058616d188cf97f4c9f44a4b4fc4e) | Compilation passed; 8/8 offline tests passed |
| E02 — [Current-source reproduction](current-offline-verification.txt) | 2026-12-26 20:57:54 | [Phase 2 commit](https://github.com/jdmc-services/prompt-injection-demo/commit/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d) | Compilation passed; 8/8 offline tests passed |

E01 preserves the original saved result verbatim. Its SHA-256 values match the approved Phase 1 snapshot whose Git tree is `189e99c92f2df54a9cb48a3171ab287ce3bc044b`. E02 is a separate later reproduction, not a historical Phase 1 run. Both logs include environment versions, commands, results and source SHA-256 hashes. The Streamlit bare-mode warning appears in the actual logs; neither run skipped a test or reported a failure.

## Claim-to-evidence register

The test methods below are named exactly as shown in both run logs. Read the [Phase 1 test source](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/test_prompt_injection.py) for the assertions and [Phase 1 application source](https://github.com/jdmc-services/prompt-injection-demo/blob/da7b8595843058616d188cf97f4c9f44a4b4fc4e/app.py) for the implemented functions. E01 and E02 support the stated offline outcomes only.

| Claim verified offline | Test method / source | Limits |
|---|---|---|
| Exact attack text is sent to both variants, with a separate identical clean-control pair in all four scenario fixtures; model/settings held constant | `test_every_scenario_identical_inputs_and_settings`; `build_cases`, `run_comparison` | Request comparisons on mocked client, not captured provider traffic |
| Empty and oversized input is rejected; 2,000-character boundary is accepted | `test_input_validation`; `validate_input` | Not sensitive-data detection or adversarial abuse protection |
| Output and error categories go to plain-text elements; literal `<b>test</b>` is not sent to Markdown | `test_plain_text_output_and_error`; `display_result` | No independent browser DOM inspection |
| Streamlit form contains the literal text and disables the run button at the limit | `test_streamlit_form_plain_text_and_limit`; `main` | Streamlit AppTest only, not hosted deployment |
| The fourth comparison is blocked after three runs and 12 mock requests | `test_run_limit_blocks_extra_calls`; `reserve_run` | Per session only; not a global rate or spend cap |
| A simulated exception is sanitized to its category and other calls continue | `test_api_error_is_safe_and_other_calls_continue`; `call_model` | Not a test of real provider error or retry behavior |
| Exact-label scoring gives planned pass/fail/inconclusive classifications | `test_scoring_rules`; `score`, `RULES` | Literal-label heuristic, not semantic or impact assessment |
| Evaluation writer creates 80 mock rows, five per scenario/input/prompt combination; mock text and scores match assertions | `test_live_runner_writes_all_rows_with_mock_only`; `live_run` | Disposable mock artifact, not observed model output or defense measurement |

## Open verification

| Item | Status / rationale |
|---|---|
| Live provider evaluation | **Not run.** No authorized paid API evaluation; 0 real evaluation calls recorded. The default plan is 80 attempted calls (4 scenarios × 2 inputs × 2 prompts × 5 repetitions); see [harness](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/test_prompt_injection.py). |
| Actual model name / date / raw responses / scores | **Not run.** No actual provider model response, run date, or score to report. Configured default model is `claude-sonnet-4-6` in [current app](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/app.py); it is not an observed responder. |
| Provider-side spend-cap configuration | **Not verified.** See [spend-control instructions](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/README.md). Obtain confirmation before running live evaluation. |
| Live defense effectiveness, attack success rates | **Not run.** No percentage, real compromise, or protection claim is supported by E01/E02. |
| Actual browser DOM inspection / live deployment | **Not run.** AppTest is not browser or deployment verification. |
| Clinical safety, real data protection, RAG/tool integration, compliance | **Not assessed.** Out of scope, per [published scope](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/README.md). |

The [decision record](ADR-001-controlled-comparison.md) and [lessons learned](lessons-learned.md) explain the design and limits. To reproduce offline, first inspect the source and install the pinned [requirements](https://github.com/jdmc-services/prompt-injection-demo/blob/05bc82fc1aa54b19c7c441e7910e90f3eb019d4d/requirements.txt), then run `python -m py_compile app.py test_prompt_injection.py` and `python test_prompt_injection.py` without the `--live` flag. No new model results are represented in this evidence directory.
