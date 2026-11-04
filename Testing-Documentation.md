# Project: NoTouch

## Table of Contents

- [1. Test Responsibility & Schedule](Testing-Documentation#1-test-responsibility--schedule)
- [2. Unit Testing and Integration Testing](Testing-Documentation#2-unit-testing-and-integration-testing)
- [3. AI Module Testing](Testing-Documentation#3-ai-module-testing)
- [4. Acceptance Testing](Testing-Documentation#4-acceptance-testing)
- [5. Alpha & Beta Testing](Testing-Documentation#5-alpha--beta-testing)

# 1. Test Responsibility & Schedule

The table below records the team's current testing responsibilities. Assignments may change as implementation needs develop; any changes will be recorded here. Submitted plans and thresholds will be retained, with revisions documented rather than silently replacing the original commitments.

The feature author writes and maintains the relevant tests alongside the implementation. A reviewer checks the tests before merging. Applicable Android unit/integration tests, Python tests and Android lint checks must pass before a change is merged; skipped checks must be identified and justified. Device experiments use a recorded build so results can be traced to the tested implementation.

| Iteration | Component / Test Area | Responsible Member | Responsibility |
|---|---|---|---|
| 3 | Main gaze pipeline | Anna | Develop the evaluation tools and frozen case protocol, declare metrics and thresholds before collection, and record, analyze and report performance against those criteria. |
| 3 | Clicking | Josephine | Write and run unit/integration tests for dwell selection, cancellation and repeated-click prevention, including integration with accessibility taps. |
| 3 | Scrolling | Yoonseon | Write and run unit/integration tests for mode entry/exit, direction selection, timing and scroll execution. |
| 3 | Text entry | Josephine | Write and run unit/integration tests for recognition callbacks, focused-field insertion, cancellation and error handling. |
| 3 | Assisting interaction | To be assigned | Write and run unit/integration tests for candidate selection, assisted actions, cancellation and changes to the underlying screen. |
| 4 | Setup and calibration | Gyulim | Conduct device-based acceptance tests for permissions, tracking startup and calibration; record outcomes and recovery from unsuccessful setup. |
| 4 | Clicking and scrolling | Anna | Conduct the planned normal and negative acceptance tests, preserve trial records and observations, and report success rates, unwanted actions and completion times. |
| 4 | Text entry | Josephine | Conduct acceptance tests for entering text into the intended field and handling unsuccessful or interrupted input. |
| 4 | Assisting interaction | Yoonseon | Conduct acceptance tests for choosing the intended action through assistance, including cancellation and stale-screen scenarios. |

Acceptance-test owners complete their plans during Iteration 3 and execute and report the UAT results in Iteration 4.

# 2. Unit Testing and Integration Testing

*Iteration 3 updates are pending from the feature owners. The existing Iteration 2 plan and results will be retained when this section is updated.*

# 3. AI Module Testing

## Plan

### Objective and scope

Evaluate whether the gaze pipeline produces sufficiently accurate, stable and timely screen coordinates for later interaction features.

The tested pipeline is: front camera → MediaPipe Face Landmarker → iris/face features → personal nine-point calibration model → exponential smoothing. The measured output is the smoothed coordinate supplied to the application. The model already clamps predictions to the screen.

This evaluation covers the home-screen candidate at build `a8f08696afd3a550bd20c9d4c52fd657123fcdcb`. It does not establish performance for later builds or for clicking, scrolling, text entry or assisting interaction. Text entry and assisting interaction remain ongoing work.

### Frozen evaluation set

The committed case file is `docs/evaluation/iteration3/protocol.json`, [protocol 2.0.0][eval-protocol].

It defines **32 presentation cases at 16 distinct target positions**:

- A 4 × 4 grid, with normalized X and Y coordinates of 0.20, 0.40, 0.60 and 0.80.
- Two passes: a serpentine order from the top-left, followed by the reverse order.
- A unique case ID, target coordinate and timing window for each presentation.
- 2.5 seconds per presentation: 1 second settling, excluded from spatial metrics, followed by 1.5 seconds measurement.
- 80 seconds per session.

These are predefined live test cases. The input instruction is to fixate on the displayed target; camera-derived inputs are recorded during execution. The 32 cases are repeated presentations, not 32 distinct coordinates or independent participants.

The case definitions and thresholds were committed in [`086e87a`][pre-run] on **2026-11-02 at 11:02 KST**, before the first included session at 11:55 KST. Recorded inputs are preserved in [`data/raw/ANNA/`][raw-data], with the selected sessions in [`analysis-inputs.json`][selection] and frozen checksums in [`raw-inputs.sha256`][frozen].

After submission, existing cases will not be edited or removed. Any additions will receive new case IDs and be documented.

### Ground truth and evaluation design

The reference label is the target's predefined screen coordinate. Anna participated in the live sessions by looking at each displayed target. Reference coordinates were generated by the protocol, not manually inferred from the predictions.

No independent eye tracker measured actual eye direction. Results are therefore **target-referenced gaze errors**: participant fixation error can contribute to the measurements. The blind mode hides the pointer to reduce feedback-driven adjustment.

Each session follows a fresh nine-point calibration, completed in the same tracking run. Calibration inputs are saved and refitted to verify that they reproduce the active model. The evaluation targets differ from the calibration targets.

Prior TA consultation about this live evaluation methodology is not documented in the available evaluation record.

### Assertion method per case

Attempts are assigned to cases using their frame-acceptance timestamps. Only valid measurement-window samples contribute to spatial metrics. Invalid attempts remain in availability accounting; missing coordinates never become zero error.

For each valid sample, normalized error is:

`error = sqrt((predicted_x - target_x)^2 + (predicted_y - target_y)^2)`

Here, `predicted_x/y` denotes the measured smoothed output. Each axis is normalized by its display dimension. This is not a percentage of the screen diagonal.

A presentation passes only when it is fully shown, has at least 10 valid samples, valid-attempt coverage of at least 0.80, and mean sample error no greater than 0.10.

For diagnostic spatial summaries, technical eligibility requires a complete presentation, at least 10 valid samples and coverage of at least 0.50. Eligibility alone does not mean success. Session p95-error and jitter criteria require at least 26 of 32 eligible presentations.

Jitter is the RMS spread around a presentation's own mean coordinate. Signed bias and the fraction of samples affected by model clamping are additional diagnostics.

### Predeclared thresholds

| Criterion | Pass condition |
|---|---|
| Successful presentation | Complete; ≥10 valid samples; coverage ≥0.80; mean error ≤0.10 |
| Successful-presentation rate | ≥80% of all 32 planned presentations |
| p95 presentation error | ≤0.20 normalized units; nearest-rank p95 of eligible presentation mean errors |
| Mean per-presentation jitter RMS | ≤0.05 normalized units |
| Tracking availability | ≥90% of measurement-phase processing attempts produce valid coordinates |
| Valid sample rate | ≥10 valid samples/s over the planned 48 seconds of measurement windows |
| p95 processing latency | ≤200 ms, including all run attempts with measured latency |

A session passes only if all six session-level criteria pass. Incomplete runs cannot pass, and logging loss or integrity failures prevent a valid passing verdict. Thresholds are compared using unrounded values.

Exact numerical replay is an additional integrity check. It is not the sole performance criterion; performance is judged using the numeric tolerances above.

### Test settings and reproduction

| Setting | Value |
|---|---|
| Evaluated build | `a8f08696afd3a550bd20c9d4c52fd657123fcdcb`, clean |
| Pipeline | `home_screen_candidate`, based on `30be1cf` |
| Landmark model | MediaPipe Face Landmarker float16 v1; Tasks Vision 0.10.26 |
| Camera library | CameraX 1.4.2 |
| Calibration | Personal nine-point `GazeModel`; independently fitted before each session |
| Filtering and cadence | Exponential smoothing factor 0.28; minimum accepted-frame interval 66 ms |
| Protocol / log schema | 2.0.0 / 3 |
| Device | Samsung SM-S918N, Android 16, 1080 × 2316 px, portrait |
| Declared conditions | 40 cm; indoors with good lighting; contact lenses |
| Analysis environment | Windows; Python 3.14.6; matplotlib 3.11.2; replay requires JDK 17/21 and Android SDK 35 |
| LLM prompt, temperature and decoding parameters | Not applicable |

Each session's metadata records the model asset hash, display geometry and configuration. Its `model_snapshot.json` preserves the calibration inputs and fitted parameters.

Use the [evaluation snapshot][eval-report] at commit `72411ec35d5d6e9547c322de3d7a14e65812b82e`. From its repository root, run:

```powershell
python -m pip install -r tools/gaze_eval/requirements-plot.txt
python tools/gaze_eval/gaze_eval_data.py verify docs/evaluation/iteration3/data/raw
python tools/gaze_eval/gaze_eval_data.py check-frozen docs/evaluation/iteration3/data/raw docs/evaluation/iteration3/data/raw-inputs.sha256
.\gradlew.bat :app:testDebugUnitTest --tests dev.gazedot.EvaluationReplayRunner -PgazeReplaySession=docs/evaluation/iteration3/data/raw -PgazeReplayOut=docs/evaluation/iteration3/data/derived/replay
python -B tools/gaze_eval/analyze_gaze_eval.py docs/evaluation/iteration3/data/raw --out docs/evaluation/iteration3/data/derived --selection docs/evaluation/iteration3/data/analysis-inputs.json --source-label "ANNA S1 + S3, build a8f08696afd3a550bd20c9d4c52fd657123fcdcb, selection analysis-inputs.json"
Get-Content docs/evaluation/iteration3/data/derived/report.md
```

Replay reruns the numerical model and smoothing from recorded inputs; it does not rerun camera capture or landmark detection. Figure and diagnostic regeneration commands are in the [full report][eval-report].

For future collection, use a recorded instrumented build, a fixed phone position and declared viewing conditions. Complete a fresh calibration, run the 80-second blind protocol, export and verify the recording, append its unique session ID to the selection, and freeze the inputs before analysis. Never overwrite existing recordings. Keep different builds, protocols or conditions in separate analysis groups. A changed pipeline requires its own identified build and dataset.

## Results — 2026-11-02

Two complete sessions were recorded by Anna under the settings above. Both used independent calibrations. The recorded labels are **ANNA / S1** and **ANNA / S3**; they have not been renamed.

| Session | Successful /32 | Mean error | p95 error | Jitter | Availability | Valid/s | p95 latency | Verdict |
|---|---|---|---|---|---|---|---|---|
| ANNA / S1 `afe0cec4` | 2 (6.25%, FAIL) | 0.250 | 0.381 FAIL | 0.0450 PASS | 100.0% PASS | 11.56 PASS | 59.1 ms PASS | **NOT_MET** |
| ANNA / S3 `5333a1c9` | 1 (3.13%, FAIL) | 0.252 | 0.385 FAIL | 0.0472 PASS | 99.8% PASS | 11.48 PASS | 57.7 ms PASS | **NOT_MET** |

Error and jitter are in normalized units. Mean error is diagnostic. The participant-level result is **3/64 successful presentations (4.7%), NOT_MET**. Session p95 values are not averaged.

All 32 presentations were technically eligible in each session. Checksums passed, no logging loss was reported, and replay reproduced all 925 and 923 processed attempts exactly.

One earlier run, `eval-20261102T025300Z-a459e68a`, was interrupted with Back after about 10 seconds. It was excluded for incompleteness, not accuracy; its exclusion and archived export are recorded in the selection manifest. Pilot data are excluded.

Full numerical results are in [`data/derived/`][derived], particularly `sessions.csv`, `presentations.csv` and `summary.json`.

### Figures

The four figures are available in the [figures directory][figures].

**Figure 1. ANNA / S1: target vs mean estimated gaze.**

<!-- Insert anna_s1_afe0cec4_gaze_map.png here. -->

**Figure 2. ANNA / S1: mean target error by pass.**

<!-- Insert anna_s1_afe0cec4_target_error.png here. -->

**Figure 3. ANNA / S3: target vs mean estimated gaze.**

<!-- Insert anna_s3_5333a1c9_gaze_map.png here. -->

**Figure 4. ANNA / S3: mean target error by pass.**

<!-- Insert anna_s3_5333a1c9_target_error.png here. -->

Crosses show targets and circles show mean estimates; arrows indicate displacement. Target means weight the two presentations equally. Bars show mean individual-sample error, which can remain large even when errors cancel in the mean position. The dashed 0.10 line is only the error part of the presentation-success rule.

### Interpretation and failure analysis

Availability, throughput, latency and jitter met their targets in both sessions. Accuracy did not: only three presentations succeeded, and p95 error was about 0.38 against a target of 0.20. Jitter and throughput passed with relatively small margins.

The main pattern was systematic upward displacement. Vertical bias was −0.208 in S1 and −0.206 in S3, approximately 480 px. The predicted vertical range was compressed: targets spanning Y = 0.20–0.80 produced row-average estimates of approximately 0.07–0.51 and 0.12–0.50. Bottom-row mean error was 0.316 and 0.340, compared with 0.203 and 0.160 for the top row.

Horizontal bias changed with calibration: +0.103 in S1 and −0.061 in S3. The model clamp was active on 21.6% and 11.6% of valid samples, so bounded output does not demonstrate an absence of underlying overshoot.

Pass 2 was worse for 15/16 targets in S1 and 13/16 in S3. Mean error increased from 0.182 to 0.318 and from 0.206 to 0.299. Because the second pass was both later and reversed, these results do not isolate drift from presentation-order effects.

Target-to-centroid distances of 0.244 and 0.241 were close to the overall mean errors of 0.250 and 0.252. This supports systematic displacement as the dominant observed limitation. Calibration mapping and within-session drift are possible explanations, not established causes.

**Conclusion:** this candidate build provided stable and timely tracking for the tested participant, but failed the declared accuracy criteria. The measurements do not establish reliable small-button selection. No pipeline improvement is claimed from these results.

### Known issues and future work

- One participant, one phone and two sessions limit generalization.
- Targets provide an operational reference, not independent eye-direction ground truth.
- Model clamping limits interpretation of off-screen errors.
- Viewing conditions were declared; processing latency excludes physical eye-to-display delay.
- Results apply to the evaluated build and do not validate later interaction changes.

Planned follow-up work is to compare repeated independent calibrations, examine calibration/evaluation vertical feature ranges, separate time from target order, and repeat measurements at controlled viewing distances. Any revised mapping or calibration rule must be tested on new recordings rather than fitted and assessed on these same targets.

# 4. Acceptance Testing

## Plan — Iteration 3

UAT stories, acceptance criteria and procedures are defined in Iteration 3. Story text must not be modified after Iteration 3. Results will be reported in Iteration 4 with pass/fail, test date, tester and deviations from the criteria.

The clicking and scrolling plans below are drafted. The remaining rows are intentionally incomplete and must be completed by their owners before the Iteration 3 submission.

Tests use an identified build, completed calibration, active tracking and the required accessibility permission. The phone is fixed in portrait orientation at a measured distance, with lighting and eyewear recorded. Manual preparation is allowed between trials; measured actions use eye control.

The initial click/scroll procedures use a controlled practice screen with a counter button and scrollable list. They test actual accessibility interactions on that screen; they do not establish compatibility with every third-party application.

| UAT | Acceptance Criteria | Test | Tester |
|---|---|---|---|
| **UAT-01 — Setup and calibration** | | | Gyulim |
| **UAT-02 — Clicking.** As a user, I want to select an intended button by holding my gaze on it so that I can activate a control without touching the screen. | **Normal:** after the start cue, the intended button activates exactly once within 5 s. No additional activation occurs during the following 2 s after the participant looks away. At least **16/20 trials** must meet these conditions.<br><br>**Negative:** a brief 0.5 s glance, followed by looking away for 2 s, must not activate the button. Require **0 unwanted activations in 10 trials**. | **Test 1 — Normal:** complete calibration, turn scroll mode OFF and display the counter button. Record the initial count. At GO, look at the button until activation or the 5 s deadline; then look at the neutral mark for 2 s. Record the counter change, time and any unintended action. Repeat 20 times, looking away between trials to release the previous selection.<br><br>**Test 2 — Negative:** with tracking and controls active and scroll mode OFF, record the count, look at the button for 0.5 s using timed cues, then look at the neutral mark for 2 s. Record any increment, including delayed activation. Repeat 10 times. | Anna |
| **UAT-03 — Scrolling.** As a user, I want to enable scrolling, move content in the intended direction and turn scrolling off so that I can navigate a page without touching the screen. | **Normal:** starting with scroll mode OFF, the participant enables it and actual movement in the requested direction begins within 5 s of GO. Following the stop cue, the mode turns OFF within 3 s. Allow 1 s for an ongoing animation to finish, then require no movement for 2 s. Wrong-direction movement or an unintended activation fails the trial. Require **≥8/10 successful UP trials and ≥8/10 successful DOWN trials**.<br><br>**Negative:** while tracking and controls are active but scroll mode is OFF, gaze toward the upper/lower region and ordinary single bilateral blinks must not enable the mode or move the list. Require **0 unexpected mode activations and 0 movements in 10 trials**. | **Test 1 — Normal:** position the list away from both boundaries. Alternate DOWN and UP for 20 trials. At GO, wink to enable scrolling and look at the requested upper/lower region. At the stop cue, return to the neutral mark and wink to disable the mode. Record mode changes, first movement time, direction and movement during the quiet window. Reset list position only between trials. DOWN means increasing scroll position/revealing later items.<br><br>**Test 2 — Negative:** keep scroll mode OFF and the list away from boundaries. Conduct five upper-region and five lower-region trials, each lasting 5 s. Do not intentionally wink or double-blink. Record any mode activation or real list movement. | Anna |
| **UAT-04 — Text entry** | | | Josephine |
| **UAT-05 — Assisting interaction** | | | Yoonseon |

Record every attempted trial, including failures and interruptions. Keep unstarted trials separate. An unavailable input stream cannot establish a successful negative test. Use counter changes and real list movement as evidence; a dispatched gesture alone is insufficient.

Preserve automatic records and human observations separately, with trial IDs and video timestamps where available. Report success counts, unwanted-action counts and task times. These prototype thresholds are team-defined targets, not evidence of reliability for all users or applications.

# 5. Alpha & Beta Testing

To be completed in Iteration 5.

[eval-report]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/README.md
[eval-protocol]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/086e87a63e632e3136e4dd1ed94b929bd2300bdc/docs/evaluation/iteration3/protocol.json
[pre-run]: https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/086e87a63e632e3136e4dd1ed94b929bd2300bdc
[raw-data]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/raw/ANNA
[selection]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/analysis-inputs.json
[frozen]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/raw-inputs.sha256
[derived]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/derived
[figures]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/figures