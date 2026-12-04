# Project: NoTouch

## Table of Contents

- [1. Test Responsibility & Schedule](Testing-Documentation#1-test-responsibility--schedule)
- [2. Unit Testing and Integration Testing](Testing-Documentation#2-unit-testing-and-integration-testing)
- [3. AI Module Testing](Testing-Documentation#3-ai-module-testing)
- [4. Acceptance Testing](Testing-Documentation#4-acceptance-testing)
- [5. Alpha & Beta Testing](Testing-Documentation#5-alpha--beta-testing)
- [6. Feature Evaluation](Testing-Documentation#6-feature-evaluation)
# 1. Test Responsibility & Schedule

The table below records the team's current testing responsibilities. Assignments may change as implementation needs develop; any changes will be recorded here.

| Iteration | Component / Test Area | Responsible Member | Responsibility |
|---|---|---|---|
| 3 | Main gaze pipeline | Anna | Develop the evaluation tools and frozen case protocol, declare metrics and thresholds before collection, and record, analyze and report performance against those criteria. |
| 3 | Setup and calibration | Gyulim | Review and run shared tests for calibration fitting, fresh inputs, model replacement and cancellation; document results and prepare UAT-01. |
| 3 | Clicking | Josephine | Write and run unit/integration tests for dwell selection, cancellation and repeated-click prevention, including integration with accessibility taps. |
| 3 | Scrolling | Yoonseon | Write and run unit/integration tests for mode entry/exit, direction selection, timing and scroll execution. |
| 3 | Text entry | Josephine | Write and run unit/integration tests for recognition callbacks, focused-field insertion, cancellation and error handling. |
| 3 | Assisting interaction | To be assigned | Write and run unit/integration tests for candidate selection, assisted actions, cancellation and changes to the underlying screen. |
| 4 | Setup and calibration | Gyulim | Conduct device-based acceptance tests for permissions, tracking startup and calibration; record outcomes and recovery from unsuccessful setup. |
| 4 | Clicking | Josephine | Coordinate normal and negative acceptance tests for dwell selection, preserve trial records and observations, and report correct selections, unwanted actions and completion times. |
| 4 | Scrolling | Anna | Coordinate normal and negative acceptance tests for mode changes and directional scrolling; preserve trial records and report successful movement, unwanted actions and stopping behaviour. |
| 4 | Text entry | Yoonseon | Design text entry from scratch to build the finalized version, introduce AI using feature, and run unit tests to handle errors. |
| 4 | Assisting interaction | Yoonseon | Conduct acceptance tests for choosing the intended action through assistance, including cancellation and stale-screen scenarios. |
| 4 | Recovering from error | Yoonseon | Conduct tests for errors where the app cannot detect users' eyes and check whether it helps the user to use the app and recover from error. |
| 5 | Retargeting against the basic pipeline | Anna / Josephine | Plan and run a matched accuracy comparison of baseline and retargeted outputs. Declare criteria before collection, control calibration and viewing conditions, preserve trial data, and report target error, correct selections and unintended activations. |

Iteration 3 rows retain the historical responsibilities. Iteration 4 rows identify the current owners for acceptance-test preparation, follow-up and reporting; the external UAT testers are recorded separately in Section 4. The baseline-versus-retargeting accuracy comparison is planned for Iteration 5 and has not yet been executed.

# 2. Unit Testing and Integration Testing

## ⚙️ Setup and Calibration

Owner: Gyulim. The contribution reports existing tests executed and reviewed for Iteration 3; these shared suites are not claimed as newly authored tests.

### Scope and implementation reference

The tests cover calibration fitting, input freshness, safe model replacement, cancellation and delivery of gaze coordinates to the tutorial. The automated-test reference is `main` at `fd387ccf785582c016793da30c5789e5153e9253`; the contribution's documentation branch is `setup-calibration-iter3`.

Calibration fits a personal mapping from iris features to screen coordinates; it does not retrain MediaPipe. The tested state logic saves an accepted calibration before activating it and retains the previous model when recalibration fails or is cancelled.

### GazeMathTest — 3 tests

| Test | What it checks |
| -- | -- |
| recoversMappingAtUnseenPoint | Fits synthetic anchors and predicts an unseen coordinate within tolerance; rejects a large face-position change and invalid input. |
| rejectsStationaryEyesAndContradictoryCalibration | Rejects insufficient eye variation and inconsistent calibration anchors. |
| medianRejectsOutlier | Reduces the effect of an extreme feature outlier using the median. |

### TrackerStateIntegrationTest — 10 tests

| Test | What it checks |
| -- | -- |
| startingRecalibrationKeepsSelectedAndSavedModelsAndCancelsActions | Retains the previous model and cancels pending actions when recalibration starts. |
| successfulExplicitCalibrationSavesBeforeReplacingTheModel | Saves calibration before making its model active. |
| failedCalibrationKeepsPreviousModelsAndClearsCollection | A rejected fit does not overwrite the previous model. |
| cancelledOrInterruptedCalibrationCannotBeSavedByALateCallback | A cancelled session cannot save through a delayed callback. |
| supersededSessionCannotReplaceTheModelOrEndNewCollection | An older session cannot overwrite or end a newer session. |
| storageFailureKeepsPreviousModelAndClearsCollection | A throwing save callback retains the previous model and exits collection. |
| deliveryAndShutdownClearAllCoordinatesWithoutChangingSelectedModel | Clears tracking coordinates without deleting the selected model. |
| homeAndSettingsBlockGeneralControlsAndCancelPendingActions | Blocks general controls in the home/settings state and cancels pending actions. |
| homeCannotStartCalibrationWithMissingStaleOrFutureEyeFeatures | Missing, stale and future-dated inputs cannot enable calibration. |
| trackingShutdownCancelsCalibrationAndKeepsThePreviousModelAndSavedValues | Stopping tracking cancels calibration and prevents delayed saves. |

### ScreenGazeIntegrationTest — 8 tests

These are shared JVM integration tests for the boundary between gaze estimation, calibration and the tutorial.

| Test | What it checks |
| -- | -- |
| cameraPipelineDeliversTheSameFinalPointAndTimestampToTutorial | Delivers the final coordinate and timestamp consistently to the tutorial. |
| bridgeDoesNotPredictAgainOrUseRawOrCloudCandidateCoordinates | Uses the final smoothed point without substituting another candidate. |
| offscreenPointSurvivesDeliveryButCannotSelectTutorial | Off-screen coordinates cannot activate the tutorial button. |
| bridgePreservesInvalidQualityAndMissingPoints | Invalid tracking quality, missing points and non-finite coordinates remain invalid. |
| queuedCameraFramesAreNotMadeFreshByDeliveryTime | Delayed delivery cannot make an old sample appear fresh. |
| normalizedTargetsAndHitTestsUseTheSameDisplayAndInsetOffset | Calibration targets and tutorial hit tests use consistent display coordinates. |
| invalidCameraObservationResetsDwellAndRequiresAnotherFullSecond | Closed, uncertain or lost eyes reset tutorial dwell. |
| calibrationUsesFreshUnderlyingFeaturesWhenTheSelectedModelRejectsThePose | Fresh features remain available for recalibration when the current model rejects the pose. |

### Commands and environment

Run from the Android repository root with JDK 17 and the Android SDK configured:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug --no-daemon --console=plain
```

The reported Windows host required process-local `JAVA_HOME` pointing to JDK 17 and `JAVA_TOOL_OPTIONS=-Djdk.net.unixdomain.tmpdir=Z:/notouch-nonexistent-socket-dir` to work around a Java loopback-socket error. That path must remain nonexistent. This is a host workaround, not an app requirement.

### Results — 2026-11-06

| Check | Actual result |
| -- | -- |
| Three setup/calibration-related suites listed above | 21 passed; 0 failures |
| Full project JVM suite at the stated reference, including those 21 tests | 92 passed across 11 suites; 0 failures, 0 errors, 0 skipped |
| Debug APK assembly | PASS |
| Android lint | 0 errors, 42 warnings; warnings remain unresolved |
| Setup/calibration code coverage | Not reported; no coverage measurement or report was supplied |

The 21 tests are included in the 92-test total. These counts describe the stated reference build and are not added to the test counts from Anna's separate gaze-evaluation branch.

Evidence files reported in `docs/iteration3/evidence/`:

- `setup-calibration-gradle-2026-11-06.txt`
- `setup-calibration-junit-2026-11-06.csv`
- `setup-calibration-lint-2026-11-06.txt`

### Limitations

These JVM tests do not exercise real camera images, Android permission dialogs, actual disk-failure rollback or physical-device lifecycle behaviour. Synthetic coordinate tests do not establish real-world gaze accuracy. Preliminary device observations for this feature are recorded under UAT-01 below.


### Iteration 4 automated verification — v29

Recorded v29 verification: **126 JVM tests, zero failures/errors**, debug APK build and Android lint completed successfully. These are whole-application suite results, not 126 new calibration tests. Existing results were inspected for this documentation update; tests were not rerun solely to edit the wiki.

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug -PtargetAbi=arm64-v8a --offline --no-daemon --console=plain
```

Relevant evidence includes `CalibrationAuditTest.kt`, the app's other calibration/model tests, Gradle JUnit XML results and `build-audit-v29-final.log`. The CPU model smoke test checks loading and expected fixture behavior, not gaze accuracy on people. Synthetic tests exercise fitting and rejection logic; they cannot establish physical-device usability.

Implementation details and evidence limits are recorded in [`docs/calibration-audit-v29.md`](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/0b65352/docs/calibration-audit-v29.md).

Reference: `gaze-tracking-improvements` at `0b65352`. These results belong to the five-target iTracker branch, not the earlier nine-point baseline. See [Design Documentation](Design-Documentation#327-calibration-and-gaze-accuracy--iteration-4) for the implementation.


## 👆 Clicking

### TutorialDwellTest — 9 tests

| Test | What it checks |
| -- | -- |
| slowProcessingDoesNotExpireContinuousResultsBetweenFrames | Slow processing between fresh samples does not incorrectly cancel continuous dwell. |
| durationStartsWhenFirstValidResultArrivesNotWhenItWasCaptured | Dwell timing starts when the first valid gaze result arrives. |
| receiptGapStillExpiresEvenWhenCaptureTimestampsAreClose | A long pause between received samples resets dwell, even if their capture times are close. |
| selectsOnlyAfterOneSecondOfFreshSamples | Selection happens only after one second of fresh gaze samples on the button. |
| leavingButtonOrInvalidGazeRestartsTheFullSecond | Looking away or providing invalid gaze resets progress; a full dwell is then required. |
| missingFramesExpireWithoutSelectingAndCannotBridgeAGap | Missing samples cannot count toward dwell or bridge a gap to selection. |
| rejectsStaleFutureAndRepeatedSamples | Stale, future-dated, or repeated samples are rejected. |
| convertsNormalizedDisplayCoordinatesToActualButtonScreenBounds | Normalized gaze coordinates are mapped to the button’s screen bounds correctly. |
| enlargedTutorialAcceptsTheEntireBoxIncludingPreviouslyExcludedEdges | The enlarged tutorial button bounds include the intended edge area. |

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

<img width="450" alt="Gaze map" src="https://github.com/user-attachments/assets/c3ee0b2c-2f54-4c91-acb4-66b0596fd324" />
<img width="450" alt="Target error" src="https://github.com/user-attachments/assets/cee6cdbd-2fc9-4078-866d-64c12e41f811" />

<img width="450" alt="Gaze map" src="https://github.com/user-attachments/assets/39259dba-36fa-4941-a7a4-d1ef5aa532ba" />
<img width="450" alt="Target error" src="https://github.com/user-attachments/assets/f941a235-9663-4d70-8215-f96a6eb9e2a9" />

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

# 4. Acceptance Testing

## Heuristic Evaluation Reflection

Iteration 3 HE identified problems with tracking feedback, calibration, recovery and interaction guidance. The following table summarizes the findings and the proposed directions for usability improvements during Iteration 4.

| HE finding and impact | Proposed action |
|---|---|
| **Unclear tracking status.** Users could not reliably distinguish lost tracking, unavailable input and paused controls, making pointer disappearance difficult to interpret. | Show persistent, clearly distinguishable tracking states and explain why control is unavailable. Make setup instructions reflect completed permissions and distinguish camera operation from readiness for gaze interaction. |
| **Fragile calibration.** Repeated attempts and strict positioning made setup difficult and reduced confidence in the resulting pointer. | Improve guidance on viewing distance, lighting and head position. Test tolerance to small natural movements and evaluate alternative calibration procedures under controlled conditions. Assess calibration completion separately from pointing accuracy. |
| **Weak recovery support.** Users received insufficient guidance when tracking failed and could not easily determine how to regain control. | Provide actionable troubleshooting messages and clear retry, recalibration and rest/resume options. Explain when recalibration is needed and ensure that recovery remains accessible when gaze input is unavailable. |
| **Lengthy, blocking tutorial.** Difficult practice tasks could prevent users from progressing, while completion feedback was insufficiently clear. | Shorten instructions and present one action at a time. Make progress and successful completion visible, investigate selection bottlenecks, and provide clear retry/help options when a practice step cannot be completed. |
| **Poor instruction visibility.** Small text and bottom-of-screen messages made guidance harder to read and important controls difficult to locate. | Enlarge essential instructions and completion indicators, use consistent text sizing, and position guidance and controls clear of system navigation. Check readability and accessibility at different screen heights. |
| **Unreliable wink recognition.** Some intended gestures were missed, making mode control unpredictable and increasing the effort required to complete tasks. | Evaluate deliberate winks separately from ordinary bilateral blinking, recording missed detections and false activations. Keep the active mode visible and consider an explicit alternative control for users who cannot reliably perform the gesture. |

Source: [Iteration 3 HE feedback](https://docs.google.com/spreadsheets/d/1iMfJL5WVceoqJtrxSlWqoYV7PUD6TopICA9SSdY3OY4/edit).

## Plan — Iteration 3

The existing UAT-01–03 criteria are retained below. Text-entry and text-assistance cases are summarized from the current [UAT workbook](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit?gid=351641391#gid=351641391). The **Tester** column identifies the current Iteration 4 feature owner responsible for preparation and reporting; actual Cycle 1 tester identities are listed with the results.

| UAT | Acceptance Criteria | Test | Tester |
|---|---|---|---|
| **UAT-01 — Setup and calibration.** As a user, I want to grant permissions, start tracking and calibrate the pointer so that I can begin using gaze controls and recalibrate when needed. | **Normal:** granting overlay and camera permissions permits tracking startup. With tracking running and fresh eye features available, following nine targets completes calibration and opens the tutorial. Recalibration can complete, and the app remains usable after restarting. Compatible saved-model reuse must be checked separately from startup.<br><br>**Negative:** missing required tracking permissions must block tracking. Cancelled, interrupted or failed recalibration must not replace the previous model or report false completion. Stale or invalid gaze input must not advance selection.<br><br>**Performance:** record startup and calibration duration, retries and failures. No timing verdict is assigned without recorded durations. Calibration completion alone does not demonstrate accurate pointing. | **Test 1 — Normal:** grant overlay and camera permissions, start tracking and follow all nine calibration targets. Confirm completion and tutorial availability. Recalibrate, then close/reopen the app and restart tracking. Check compatible saved-model reuse separately before starting another calibration. Record each outcome, duration, retries and observed pointing accuracy. Enable accessibility separately when testing global interaction.<br><br>**Test 2 — Negative:** deny a required tracking permission, confirm tracking is blocked, then grant and retry. With an existing calibration, start another collection and cancel it; separately interrupt collection by stopping tracking. Confirm no successful replacement is reported and the previous model is retained. Record each scenario separately; rejected fits and stale/invalid inputs are also covered by the automated suites above. | Gyulim |
| **UAT-02 — Clicking.** As a user, I want to select an intended button by holding my gaze on it so that I can activate a control without touching the screen. | **Normal:** after the start cue, the intended button activates exactly once within 5 s. No additional activation occurs during the following 2 s after the participant looks away. At least **16/20 trials** must meet these conditions.<br><br>**Negative:** a brief 0.5 s glance, followed by looking away for 2 s, must not activate the button. Require **0 unwanted activations in 10 trials**. | **Test 1 — Normal:** complete calibration, turn scroll mode OFF and display the counter button. Record the initial count. At GO, look at the button until activation or the 5 s deadline; then look at the neutral mark for 2 s. Record the counter change, time and any unintended action. Repeat 20 times, looking away between trials to release the previous selection.<br><br>**Test 2 — Negative:** with tracking and controls active and scroll mode OFF, record the count, look at the button for 0.5 s using timed cues, then look at the neutral mark for 2 s. Record any increment, including delayed activation. Repeat 10 times. | Josephine |
| **UAT-03 — Scrolling.** As a user, I want to enable scrolling, move content in the intended direction and turn scrolling off so that I can navigate a page without touching the screen. | **Normal:** starting with scroll mode OFF, the participant enables it and actual movement in the requested direction begins within 5 s of GO. Following the stop cue, the mode turns OFF within 3 s. Allow 1 s for an ongoing animation to finish, then require no movement for 2 s. Wrong-direction movement or an unintended activation fails the trial. Require **≥8/10 successful UP trials and ≥8/10 successful DOWN trials**.<br><br>**Negative:** while tracking and controls are active but scroll mode is OFF, gaze toward the upper/lower region and ordinary single bilateral blinks must not enable the mode or move the list. Require **0 unexpected mode activations and 0 movements in 10 trials**. | **Test 1 — Normal:** position the list away from both boundaries. Alternate DOWN and UP for 20 trials. At GO, wink to enable scrolling and look at the requested upper/lower region. At the stop cue, return to the neutral mark and wink to disable the mode. Record mode changes, first movement time, direction and movement during the quiet window. Reset list position only between trials. DOWN means increasing scroll position/revealing later items.<br><br>**Test 2 — Negative:** keep scroll mode OFF and the list away from boundaries. Conduct five upper-region and five lower-region trials, each lasting 5 s. Do not intentionally wink or double-blink. Record any mode activation or real list movement. | Anna |
| **UAT-04 — Text entry.** As a person with limited hand or arm mobility, I want to compose and edit messages using my gaze, so that I can ask my friend to change our meeting time without typing by hand. | **Normal:** selecting a frequent phrase appends it once without replacing existing text. Direct input produces the intended message; editing changes only the intended part of the draft. Selecting an AI continuation produces the intended completed message. Sending occurs once and only after explicit Send selection.<br><br>**Negative:** a 0.5 s glance at an unintended phrase card followed by 2 s looking away inserts nothing and leaves the draft unchanged. | **Test 1 — Normal:** execute workbook Text-entry steps 1–4 and 6 with their respective prepared states: open `NoTouch로 작성`, select a frequent phrase, use `직접 입력하기` to compose the request, edit `내일 오후 3시` to `내일 오후 4시`, select a continuation for `내일 오후 4시에 만`, and review and explicitly send the completed message. Check each outcome separately; reset the draft when required by the next case.<br><br>**Test 2 — Negative:** on the frequent-phrase screen, glance at an unintended card for 0.5 s, then look away for 2 s. Verify that no phrase is inserted and the draft is unchanged (Text-entry step 5). | Reassigned (new owner to be recorded by the team) |
| **UAT-05 — Assisting interaction.** The current workbook covers AI-assisted text completion within the text-entry flow. | **Recorded criterion:** when continuation candidates are visible for a prepared draft, selecting the intended candidate produces the intended finalized message.<br><br>**Coverage boundary:** the workbook does not define separate cases for general assisted actions, cancellation or stale-screen handling. Acceptance of those behaviours remains unverified. | **Source case — Text-entry step 4:** prepare `내일 오후 4시에 만`, confirm that continuation candidates are visible, select the intended candidate and compare the final text with the intended message.<br><br>This is a cross-reference to the text-entry case, not an additional executed test. Standalone positive and negative tests for broader assisting interaction still need to be specified before execution. | Yoonseon |

The workbook records **Onboarding** and **Calibration** separately within the setup/calibration scope, and includes additional **Tutorial** and **Recover from Error** blocks. Their detailed cases remain in the workbook and are included in the results below. AI continuation selection is counted once under Text entry; it does not create a separate Assisting interaction result.

Record every attempted trial, including failures and interruptions. Keep unstarted trials separate. An unavailable input stream cannot establish a successful negative test. Use counter changes and real list movement as evidence; a dispatched gesture alone is insufficient.

Preserve automatic records and human observations separately, with trial IDs and video timestamps where available. Report success counts, unwanted-action counts and task times. These prototype thresholds are team-defined targets, not evidence of reliability for all users or applications.

## Cycle 1 UAT results — Iteration 4

Cycle 1 records are dated **2026-11-16**. [Tester 1 — Kim, Jae Min](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit?gid=694894789#gid=694894789) and [Tester 2 — Jinhyeok Yang](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit?gid=936484165#gid=936484165) both list the device as **S23**. The summary below matches the companion report, `team17_iter4_uat_analysis.pdf`.

The workbook contains 55 relevant checks per tester. **A = Accepted, R = Rejected, U = unverified**. U includes Not Tested entries and one blank text-entry result per tester. The GPS example and reference-template sheet are excluded; historical calibration comments are not counted as new results.

| Area | Tester 1: A/R/U | Tester 2: A/R/U |
|---|---|---|
| Onboarding | 13/0/0 | 5/0/8 |
| Tutorial | 5/0/0 | 3/2/0 |
| Scrolling | 5/1/0 | 3/2/1 |
| Clicking | 1/0/7 | 0/1/7 |
| Text entry | 0/0/6 | 0/1/5 |
| Calibration | 0/0/8 | 0/0/8 |
| Recovery from error | 0/0/9 | 0/0/9 |
| **Total** | **24/1/30** | **11/6/38** |

### Criteria met and remaining gaps

**Met in the recorded checks:** both testers accepted the initial home-screen state, accessibility guidance, eye-detection gating, setup cancellation and blocking calibration without eye input. Both also accepted entry to the clicking tutorial, tutorial scroll activation/completion, and deliberate scroll-mode entry/exit with the expected cursor changes. Tester 1 accepted all onboarding checks; pre-granted permissions limited Tester 2's coverage.

**Not met consistently:** Tester 1 rejected horizontal scrolling. Tester 2 rejected vertical scrolling and ordinary-blink safety, reporting unintended mode changes; also rejected the calibration-completion transition and tutorial button selection, the repeated-click check, and the text-entry entry point. These are recorded failures, not proof of a single underlying cause.

**Unverified:** no trial breakdown establishes the 16/20 clicking target or the repeated UP/DOWN and negative-trial thresholds above. Most clicking safety checks, composing/editing/sending, and all separate calibration and recovery checks lack acceptance evidence. Accepted individual steps do not establish an overall pass for their user story.

### Key findings and follow-up

The main interaction issue is inconsistent target selection and mode control. Reproduce ordinary-blink versus wink behaviour, directional scrolling, and the calibration-to-tutorial transition; retest intended actions and unwanted activations after changes. A tester reported difficulty while wearing glasses, but the records do not establish glasses as the cause.

Both testers also identified unclear state or instructions, including the disabled camera-start state, stop-tracking wording, tutorial text and completion indicators. Improve those messages and layouts. The comment about settings on shorter screens warrants a layout check, rather than a claim that multiple device sizes were tested.

Test preparation blocked coverage: the practice button/start cue was unavailable to Tester 1, Tester 2 could not locate the writing entry point, and failed prerequisites prevented later checks. Verify the exact APK against the instructions, prepare the required controls/content and permission states, and record retries, assistance and blocked steps. Group follow-up testing into core flows within 45 minutes while retaining the original acceptance criteria and Cycle 1 records. Fixes require linked retest evidence before closure.

**Assessment:** basic setup and deliberate mode switching have supporting results, but reliable end-to-end hands-free use has not been demonstrated. The matched accuracy comparison of retargeting against the basic pipeline is planned for **Iteration 5**, owned by **Anna / Josephine**; no comparison result is claimed here.

## UAT-01 — Preliminary device observations, Iteration 3

Gyulim reported successful permission setup, camera startup, nine-point calibration, recalibration and app restart on the branch used by the team as main. These are qualitative observations, not a completed execution of every UAT-01 condition.

| Check | Tester-reported result |
| -- | -- |
| Permission setup | PASS — setup could be completed. |
| Camera startup | PASS — tracking could be started. |
| Nine-point calibration | PASS — calibration could be completed. |
| Recalibration | PASS — calibration could be repeated. |
| App restart | PASS — the app could be used after restarting. Saved-model restoration was not separately evidenced. |
| Gaze-point accuracy | Problem observed — pointing remained inaccurate despite successful calibration; no numeric error was recorded for this run. |

The exact APK/commit, device/OS, attempt counts, durations and test date were not supplied for this phone run. Its build is not assumed identical to the automated-test reference in Section 2 or Anna's separately measured gaze-evaluation build. No success percentage, timing verdict or quantitative accuracy result is inferred.

Permission-denial, cancellation, saved-model restoration and failure-recovery outcomes remain unverified on the device. Complete and record the planned normal and negative scenarios in Iteration 4.

### Setup/calibration issues and follow-up

- Successful setup or calibration does not establish accurate pointing; accuracy remains unresolved in the reported phone test.
- Posture and distance changes can invalidate predictions and may require recalibration. The basic model rejects large pose changes rather than fully compensating for them.
- Initial permission setup may require touch or assistance.
- Before comparing accuracy across builds, record the installed APK/commit, device and viewing conditions. Follow-up tests should use held-out targets and repeated calibrations at controlled distance and head position.

## Calibration follow-up — Iteration 4, v29

**User story:** As a user who operates the phone with gaze, I want calibration to detect unusable estimates and explain failure, so that I can retry instead of receiving an unstable pointer without guidance.

**Given** active tracking and valid eye input, **when** I follow the calibration targets, **then** an accepted mapping becomes active only after the quality checks pass; otherwise the app reports failure and retains any previous valid session mapping.

| ID | Test procedure and expected outcome | Current evidence |
|---|---|---|
| CAL4-01 | Complete the five targets with stable viewing. Record elapsed time, retries and acceptance/rejection; an accepted result activates the mapping. | Physical v29 test pending. |
| CAL4-02 | Supply unstable fixation samples. A candidate exceeding a quality limit must be rejected rather than accepted from median-anchor fit alone. | Synthetic regression test passes; device check pending. |
| CAL4-03 | Recalibrate after a successful session, then induce failure. Previous mapping remains available; rejection is explained. | Implemented; physical recovery check pending. |
| CAL4-04 | Run the six-second diagnostic after failure without a mapping. It reports raw output without inventing mapped accuracy. | Automated diagnostic coverage; device check pending. |
| CAL4-05 | Compare raw variation, unclipped mapped variation and filtered variation during one fixed-target trial. Record results without conflating smoothing with accuracy. | Instrumentation implemented; S23 recording pending. |
| CAL4-06 | Evaluate separate screen targets after successful calibration, with a fixed phone, recorded lighting/distance and pointer hidden during measurement. Preserve every trial, including failure. | Planned independent accuracy evaluation; no results claimed. |

The shared [UAT workbook](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit#gid=351641391) currently has eight Calibration scenarios marked **Not Tested** in both tester sheets. Its nine-point and saved-calibration expectations must be matched to the actual test build before reuse. Earlier owner reports indicate successful setup/calibration/recalibration on a previously used team branch but problematic pointing accuracy; they do not establish a v29 pass. Recent reports of pointer jumps and intermittent missing output motivate the diagnostic changes and remain unresolved at device-evidence level.

### Remaining calibration limitations and next steps

- Raw iTracker noise versus calibration amplification has not yet been isolated on the affected S23. Collect numeric reports before modifying input geometry or adding more filters.
- MediaPipe-derived crop geometry differs from the original model's training detector; this remains an unvalidated source of domain mismatch.
- Temporal validation at calibration targets does not establish accuracy elsewhere, robustness across head movement, or performance for different users.
- Rejected calibration may require retries; stricter quality gates do not themselves make the underlying model more accurate.
- Full head-motion/distance compensation, small-button accuracy and cross-session mapping reuse are not verified capabilities of this branch.
- Next: obtain fixed-target raw/mapped traces, identify the earliest unstable stage, address that cause, and repeat an independent target evaluation with exact APK/commit and viewing conditions recorded.

## Cycle 2 UAT Results — Iteration 5

### Purpose and Test Setup

Cycle 2 UAT evaluated whether users could complete NoTouch's setup, calibration, tutorial, gaze interaction, text entry and recovery flows. It also examined whether successful calibration translated into practical hands-free control.

| Item | Recorded information |
|---|---|
| Source | Supplied Cycle 2 UAT workbook |
| Completed result sheet | `Tester 1` |
| Participant | UAT-C2-P1 |
| Test date | 2026-11-23 |
| Device | Samsung Galaxy S23 |
| Android version / APK / source commit | Not recorded |
| Relevant checks | 55 |

The unrelated GPS example is excluded. `UAT Document` and `Tester2` contain no completed results and are not counted as additional participant sessions.

Original criteria and verdicts are preserved. Later implementation changes are not treated as verified fixes without retest evidence.

### Test Scenarios and Acceptance Criteria

Detailed Given/When/Then conditions remain in the submitted workbook.

| Area | Checks | Main scenarios and acceptance criteria |
|---|---:|---|
| Onboarding | 13 | Follow the setup sequence; grant or deny required permissions; retry after refusal; enable calibration only when fresh eye input is available. |
| Tutorial | 5 | Enter click and scroll practice after calibration and reach the completion state using the documented interaction. |
| Scrolling | 6 | Enable/disable the documented scroll mode; move content vertically and horizontally; prevent unintended scrolling from ordinary blinking or lost input. |
| Clicking | 8 | Select intended controls through sustained gaze; show dwell progress; cancel interrupted selection; prevent brief-glance, repeated and paused-control activations. |
| Text entry | 6 | Insert a phrase once; compose and edit a message; apply an intended AI continuation; reject an unintended glance; send only after explicit selection. |
| Calibration | 8 | Complete, repeat and cancel calibration safely; handle interrupted or unstable collection; check calibration reuse and large-target pointing. |
| Recovery | 9 | Show recognition-loss help after the defined interval; avoid duplicate prompts; provide troubleshooting, explicit recalibration and safe pause/resume. |

**Quantitative criteria**

- Clicking: at least **16/20 successful trials**, each producing exactly one intended activation within five seconds and no additional activation during the following two-second look-away period.
- Brief-glance safety: **zero unwanted activations in ten trials**, using a 0.5-second glance followed by a two-second look-away.
- Large-target calibration check: all five predefined regions must contain the pointer for at least one continuous second during each three-second fixation.
- Recognition-loss help: no prompt before 20 seconds; a prompt after continuous eligible loss passes that interval.

Trial-level clicking results, region-level pointing measurements and actual prompt timings were not supplied. Checklist verdicts are therefore reported separately from measured achievement of these thresholds.

### Results

| Area | Accepted | Rejected | Total |
|---|---:|---:|---:|
| Onboarding | 13 | 0 | 13 |
| Tutorial | 4 | 1 | 5 |
| Scrolling | 1 | 5 | 6 |
| Clicking | 0 | 8 | 8 |
| Text entry | 0 | 6 | 6 |
| Calibration | 8 | 0 | 8 |
| Recovery | 7 | 2 | 9 |
| **Total** | **33** | **22** | **55** |

**33/55 checks (60%) were marked Accepted.** This is checklist acceptance, not a task-completion rate or gaze-accuracy measurement.

The participant reported that inaccurate gaze control made subsequent testing difficult. Rejected downstream entries remain unchanged, but are not all interpreted as independently executed and reproduced failures.

### Key Findings

#### Calibration completion did not establish practical accuracy

All eight calibration checks were Accepted, including the large-target check. However, all clicking and text-entry checks were Rejected.

This shows that completing calibration and selecting large regions do not establish reliable small-button or keyboard interaction. The supplied records do not include region-level or trial-level measurements that would explain this difference.

**Follow-up:** evaluate independent targets of different sizes and positions, then repeat practical clicking and messaging tasks.

#### Inaccurate gaze control blocked core tasks

The participant reported repeating calibration without obtaining the intended gaze control. Five scrolling checks, all eight clicking checks and all six text-entry checks were Rejected.

These results identify a major interaction barrier, but do not establish a separate root cause for every rejected item.

**Follow-up:** record whether each check was attempted, failed, blocked by a prerequisite or not started. Preserve the original verdicts while adding this explanatory classification.

#### Tutorial instructions and observed interaction differed

The wink-dependent tutorial step was Rejected because the flow progressed without a wink.

The tested APK was not recorded, so this cannot be conclusively attributed to a specific implementation. The reviewed v76 service and tutorial use edge bars rather than requiring a wink.

**Follow-up:** retain the historical result and use a separately versioned edge-bar procedure for future tests, including actual movement and completion in all four directions.

#### Status updates affected layout and readability

Although onboarding was Accepted, the eye-detection step received satisfaction 2/5. The participant reported that blinking changed the status message and calibration-button availability, causing vertical UI movement.

Recovery guidance also changed too quickly to read when eye detection returned.

**Follow-up:** verify stable layout and readable explanations during repeated detection changes.

#### Recovery behaviour did not always match user intent

Seven recovery checks were Accepted, but pause and explicit-resume checks were Rejected. Comments described tracking returning before the participant could select rest and operation resuming based on face visibility.

The automatic-recovery check was Accepted, yet its comment also reported insufficient time to choose rest. Functional acceptance therefore did not establish satisfactory recovery usability.

**Follow-up:** test automatic help dismissal, explicit pause and explicit resume separately. Confirm that selecting rest keeps controls paused until a deliberate resume action.

#### Calibration reuse needs stronger evidence

The reopen-and-reuse check was Accepted, but the record does not establish process termination or persistent model loading.

The reviewed v76 path applies calibration in memory. Activity reopening must not be used as proof that calibration survives full process termination.

**Follow-up:** test activity reopening, service restart and process restart separately.

### Changes Since Cycle 1

Cycle 1 recorded two participants and 110 relevant checks. Cycle 2 provides one completed participant sheet with 55 checks.

| Area | Cycle 1 evidence | Cycle 2 evidence |
|---|---|---|
| Onboarding | One participant accepted all checks; the other had limited permission-state coverage. | All 13 checks Accepted; status-layout movement remained a usability issue. |
| Calibration | Separate calibration checks remained unverified. | Eight checks Accepted, with limited supporting measurements and restart details. |
| Tutorial | Transition and selection problems were reported. | Four checks Accepted; the expected-wink step was Rejected. |
| Scrolling | Directional-control and ordinary-blink safety problems were reported. | Five of six checks Rejected; inaccurate control limited testing. |
| Clicking | Reliable repeated selection and safety thresholds were not established. | All eight checks Rejected; quantitative targets remain unmet or unsupported by trial records. |
| Text entry | Entry-point difficulty and substantial unverified coverage remained. | All six checks Rejected; end-to-end messaging was not demonstrated. |
| Recovery | Separate recovery checks remained unverified. | Seven checks Accepted; pause/resume timing and guidance problems were identified. |

Cycle 2 adds recorded calibration and recovery coverage while confirming that practical control remains unresolved.

Participants, builds and conditions were not matched. Differences in acceptance proportions are not presented as controlled evidence of improvement or regression.

### Changes Reviewed and Follow-up Actions

The implementation review uses v76 / `8a1c8e8`. Because the UAT APK was not recorded, current code cannot automatically be classified as a verified post-UAT fix.

| ID | Priority | Finding and action | Current status / closure evidence |
|---|---|---|---|
| C2-01 | P1 | Reproduce inaccurate selection after calibration. | Open. Record exact build, independent target outcomes, timeouts and unintended actions. |
| C2-02 | P1 | Restore reliable end-to-end text entry. | Open. Repeat composition, editing, candidate application and explicit sending. |
| C2-03 | P1 | Align tutorial and scrolling tests with the distributed interaction. | Edge-bar implementation reviewed. Four-direction and negative-input device tests remain required. |
| C2-04 | P2 | Stabilize status layout and improve readable guidance. | A fixed-height status change exists. Device-level readability and layout retest pending. |
| C2-05 | P2 | Clarify automatic recovery versus explicit pause/resume. | Current recovery delay and notification resume path exist. Behaviour and user understanding require retesting. |
| C2-06 | P2 | Verify calibration-persistence claims. | Cross-process restoration is not established for v76. Separate restart tests are required. |

Priorities are proposed triage priorities. Each action requires an owner, planned date, linked implementation and retest evidence in the issue tracker and project schedule.

### Limitations and Assessment

- Only one completed participant sheet is available.
- APK/source commit, Android version and detailed viewing conditions are missing.
- Some rejected downstream checks reflect difficulty proceeding after inaccurate control.
- Actual task times, clicking-trial results, calibration retries and pointing measurements are not supplied.
- Historical wink-based cases do not directly validate the current edge-bar workflow.
- Accepted calibration reuse does not establish persistent restoration after process termination.
- No linked follow-up device results establish closure of the reported issues.

**Assessment:** onboarding and calibration procedures have positive recorded results, and recovery has partial supporting evidence. Reliable hands-free clicking, scrolling and message composition have not been demonstrated. Remaining work prioritizes usable control, version-matched testing and verified recovery behaviour.

# 5. Alpha & Beta Testing

## 5.1 Alpha Testing Objectives and Setup

Alpha testing evaluated whether first-time users could understand and use NoTouch's main interaction flows:

1. Calibration and tutorial.
2. Gaze-based selection.
3. Gaze-based scrolling.
4. AI-assisted message composition and sending.
5. Tracking-interruption recovery.

The evaluation collected scenario completion labels, difficulty reports, free comments and System Usability Scale (SUS) responses.

### Participants

| Participant | Test date | Prior experience with this type of app | Self-rated target-user match, 1–5 | Setup reported complete before testing |
|---|---|---|---:|---|
| A1 | 2026-11-30 | None | 2 | Yes |
| A2 | 2026-11-30 | None | 2 | Yes |
| A3 | 2026-11-30 | None | 3 | Yes |
| A4 | 2026-12-01 | None | 2 | Yes |

Participant identifiers correspond to `Tester1` through `Tester4` in the supplied workbook.

Device models, Android versions, external-app versions, keyboards and installed APK/source commits are not recorded in the supplied participant sheets.

All four participants reported that setup was complete before testing. This does not establish independent installation or permission setup without assistance.

Their target-user match ratings were 2–3/5. The results inform first-use usability but do not establish accessibility effectiveness for people with motor impairments.

### Procedure and Recording Limitations

The workbook uses three recorded outcome labels:

- `Success - unaided`
- `Success - with difficulty`
- `Failed - gave up`

These labels are preserved without retrospectively assigning assistance levels. In particular, `Success - with difficulty` does not specify whether assistance was provided.

The listed scenario times are estimates or targets, not measured completion times. No actual task-time distribution is calculated.

The Team Info sheet describes a music-app task for S2, while the participant sheets describe a map-app task. The results below follow the participant-sheet descriptions. This mismatch limits task standardization.

S2–S3 describe tutorial completion as a prerequisite, but two participants failed S1 and still recorded later outcomes. Skipping, moderator assistance and the exact continuation procedure were not recorded. Later results remain included, with that limitation stated.

## 5.2 Scenarios and Completion Criteria

| ID | Participant-sheet task | Completion criterion | Estimated time |
|---|---|---|---|
| S1 | Complete calibration and the tutorial, including directional scrolling practice. | Reach the tutorial completion screen. | 4–5 min |
| S2 | Open a map application, select the search field and Seoul National University result, and view directions using gaze selection. | Complete the intended sequence without unintended selections. | 2–3 min |
| S3 | Navigate supported screens using vertical and horizontal gaze scrolling. | Move the screen in the intended direction without unintended scrolling or hand input. | 2–3 min |
| S4 | Compose and send a meeting-time message using predictions and send a gratitude message using a prepared phrase. | Both intended messages are sent through explicit user actions without hand input during the gaze task. | 9–10 min |
| S5 | Encounter a tracking interruption and use the recovery options. | The help prompt appears and the user can choose troubleshooting or rest. | 3–4 min |

S3 includes examples involving launcher/system gestures and in-app content movement. These are different compatibility conditions and require more specific trials in follow-up testing.

## 5.3 Scenario Results

### Participant-Level Results

| Participant | S1 Tutorial | S2 Clicking | S3 Scrolling | S4 Messaging | S5 Recovery |
|---|---|---|---|---|---|
| A1 | Failed — gave up | Success — with difficulty | Success — with difficulty | Failed — gave up | Success — unaided |
| A2 | Success — with difficulty | Success — with difficulty | Failed — gave up | Failed — gave up | Success — unaided |
| A3 | Failed — gave up | Success — with difficulty | Success — unaided | Failed — gave up | Success — unaided |
| A4 | Success — with difficulty | Failed — gave up | Success — unaided | Failed — gave up | Success — unaided |

### Scenario Summary

| Scenario | Success — unaided | Success — with difficulty | Failed — gave up | Completion including difficulty |
|---|---:|---:|---:|---:|
| S1 Tutorial | 0/4 | 2/4 | 2/4 | 2/4, 50% |
| S2 Clicking | 0/4 | 3/4 | 1/4 | 3/4, 75% |
| S3 Scrolling | 2/4 | 1/4 | 1/4 | 3/4, 75% |
| S4 Messaging | 0/4 | 0/4 | 4/4 | 0/4, 0% |
| S5 Recovery | 4/4 | 0/4 | 0/4 | 4/4, 100% |

Across the 20 recorded participant-scenario outcomes:

- 6/20, or 30%, were labelled Success — unaided.
- 6/20, or 30%, were labelled Success — with difficulty.
- 8/20, or 40%, were labelled Failed — gave up.
- 12/20, or 60%, were completed when both success categories are combined.

These are descriptive counts across different scenarios completed by the same four participants. They are not 20 independent participant observations, a gaze-accuracy estimate or a population-level success rate.

### Interpretation

Recovery was the strongest recorded scenario. All four participants completed S5 unaided.

Messaging was the most serious barrier. None of the four participants completed S4.

Clicking and scrolling had higher recorded completion than messaging, but clicking was difficult for every participant who completed it. Tutorial completion was also inconsistent, with two participants abandoning it.

The results do not support a claim of reliable end-to-end hands-free phone use.

## 5.4 SUS Results

SUS was calculated from the ten 1–5 responses using the standard item scoring:

- Odd-numbered items: response minus 1.
- Even-numbered items: 5 minus response.
- Sum of adjusted item scores multiplied by 2.5.

The recorded totals match recalculation from the responses.

| Participant | SUS score |
|---|---:|
| A1 | 72.5 |
| A2 | 65.0 |
| A3 | 80.0 |
| A4 | 35.0 |
| **Mean** | **63.1** |
| **Median** | **68.8** |
| **Range** | **35.0–80.0** |

SUS is a usability score out of 100, not a task-success percentage.

The wide range indicates substantial variation in perceived usability. A3's score of 80 despite an abandoned messaging task also shows why SUS must be interpreted alongside observed scenario outcomes.

No population-level conclusion or subgroup effect is inferred from four participants.

## 5.5 Key Findings

### 5.5.1 Small-Target Selection Blocked Messaging

All four participants described difficulty selecting keyboard keys or maintaining gaze accurately enough to type.

- A1 reported that compact keys and inaccurate gaze made typing difficult.
- A2 reported difficulty looking accurately at the keyboard.
- A3 reported difficulty selecting a specific consonant because the layout was dense.
- A4 could not maintain the cursor on the intended keys long enough to complete input.

**Implication:** AI suggestions do not remove the need for reliable initial input and candidate selection. The full messaging workflow remains unusable for the tested participants even when individual assistance features are implemented.

**Follow-up:** prioritize keyboard-target selection and editing, then repeat the same two-message task. Record text correctness, time, corrections, unintended actions and any touch assistance.

### 5.5.2 Calibration Completion Did Not Guarantee Stable Control

A1 described the cursor moving back towards the centre after blinking or what the participant interpreted as mid-session recalibration. The participant reported a resulting directional offset.

A4 reported substantial cursor movement even while keeping the head still. The map application could be opened with difficulty, but the search field could not be selected.

A3 reported that small gaze deviations prevented selection even after calibration.

**Implication:** successful calibration and the presence of a moving pointer are insufficient evidence of usable targeting.

The description of “recalibration” is a participant interpretation. It does not establish whether the underlying event was recalibration, filter reset, tracking interruption or another state change.

**Follow-up:** reproduce the behaviour using a known APK and fixed targets. Compare raw, mapped and filtered observations where available, and verify that blinking or recovery does not silently redefine the gaze centre.

### 5.5.3 Tutorial Completion and Navigation Were Unreliable

A1 could not return to the tutorial after pressing Back.

A3 completed three scroll directions but reported that attempting the lower direction selected tutorial skipping instead, preventing normal completion.

A2 was unsure whether downward scrolling had succeeded or the tutorial had been exited.

A4 completed the flow with difficulty and requested clearer permission instructions.

**Implication:** tutorial failure can prevent users from learning the interaction and makes later scenario outcomes harder to interpret.

**Follow-up:** verify re-entry, separate skip and scroll regions, and base completion indicators on actual movement. Test the complete flow using the distributed build and its matching instructions.

### 5.5.4 Scrolling Was More Accessible Than Small-Button Selection, but Compatibility Varied

A3 and A4 completed S3 unaided. A4 reported that the larger scroll regions were easier to target.

A1 completed the scenario with difficulty because tracking did not remain stable.

A2 could move left and right but could not perform the edge-origin vertical gestures described for system panels and launcher navigation.

**Implication:** larger interaction regions may be easier in these sessions, but the evidence does not establish that target size alone caused the difference. Content scrolling and system gestures also require separate evaluation.

**Follow-up:** define distinct trials for vertical content scrolls, horizontal pages and system navigation. Record intended direction, actual movement and screen compatibility.

### 5.5.5 Text Spacing and Editing Need Separate Checks

A1 reported a missing space when inserting suggested text, giving an example in which `안녕하세요` and the following word were joined.

The participant also suggested larger keys and cursor movement controls.

**Implication:** an inserted candidate can be technically accepted while producing text that still needs correction.

**Follow-up:** test word completions, sentence continuations and prepared phrases separately. Inspect the final editor text, including spaces, punctuation and caret position. Check whether corrections can be performed through gaze.

### 5.5.6 Recovery Worked, but Resume Instructions Were Not Clear to Everyone

All four participants marked S5 Success — unaided.

A2 nevertheless asked whether reopening the application was the only way to return after resting.

**Implication:** successful completion of the broad recovery scenario does not establish understanding of every pause/resume path.

**Follow-up:** explicitly test notification-based resume, persistent pause and the distinction between automatic help dismissal and explicit resume.

### 5.5.7 Users Needed Guidance Beyond the Tutorial

A4 was unsure what to do after the tutorial, whether to return to the home screen, and whether gaze control remained active in other applications.

The participant also could not easily determine whether poor interaction meant incorrect use, unsuitable calibration or a need to wait.

A1 found it difficult to read instructions while simultaneously looking at a calibration target.

**Follow-up:** explain calibration before target collection, provide a short transition into another application, and make active/paused/recognition-loss states understandable without developer explanation.

### 5.5.8 Positive Feedback Supported the Product Direction

Participants valued controlling other applications without additional equipment. A3 highlighted cross-application use, and A4 described potential value for people who have difficulty using their hands.

This feedback supports continued exploration of the product concept. It does not establish that the current implementation meets the intended users' practical accessibility needs.

## 5.6 Changes Reviewed and Retest Status

The implementation review uses v76 / `8a1c8e8`. The alpha sheets do not record their installed builds, so the table distinguishes current code from verified post-alpha fixes.

| Finding | Current implementation or relevant change | Verification status |
|---|---|---|
| Tutorial instructions did not consistently match scrolling. | The reviewed service and v76 tutorial both use four-direction edge bars without requiring a wink. | Implementation reviewed; no linked participant retest supplied. |
| Downward scrolling conflicted with tutorial interaction. | The lower bar uses a navigation-aware band and the tutorial tracks actual movement. | Original failure still requires reproduction and regression testing. |
| Home status updates caused layout movement in Cycle 2. | A fixed-height status-area change exists in the reviewed history. | Physical-device readability and stability retest pending. |
| Cursor shifted after blinking or apparent recalibration. | The current pipeline contains filtering, freshness checks and post-blink handling. | Related mechanisms exist; the reported problem is not marked resolved. |
| Suggested text could omit a space. | Word-completion construction adds a trailing space; continuation and phrase paths are separate. | Reported example and all insertion paths require retesting. |
| Resume after rest was unclear. | The tracking notification provides `조작 재개`. | Path availability is implemented; independent discoverability requires testing. |
| Compact keyboard targets blocked message composition. | The current flow uses the external keyboard with AI and phrase assistance. | Unresolved at user-task level; no successful follow-up messaging results supplied. |
| Returning to the tutorial after Back was difficult. | A reliable user-facing re-entry flow requires explicit verification. | Open; no closure evidence supplied. |

No row is classified as a verified post-alpha fix without a matching build and retest record.

## 5.7 Unresolved Issues and Follow-up Actions

The priorities below are proposed triage priorities.

| ID | Priority | Issue | Follow-up and closure criterion |
|---|---|---|---|
| ALPHA-01 | P1 | Unstable gaze and inaccurate selection. | Reproduce with known targets; link the fix and repeat intended-selection, timeout and unintended-action trials. |
| ALPHA-02 | P1 | All participants abandoned messaging. | Verify initial input, corrections, prediction/phrase insertion and explicit sending in the original two-message task. |
| ALPHA-03 | P1 | Tutorial can be blocked or confused with skipping. | Complete all directions, leave/re-enter and verify completion versus skipping on the distributed build. |
| ALPHA-04 | P2 | Content-scroll and system-gesture expectations are mixed. | Define separate supported cases and report compatibility failures explicitly. |
| ALPHA-05 | P2 | Candidate spacing and editing usability. | Reproduce the reported text and verify each insertion type, final spacing and correction flow. |
| ALPHA-06 | P2 | Permission and post-tutorial guidance are insufficient. | First-time users complete the relevant flow without live developer explanation. |
| ALPHA-07 | P2 | Pause/resume discoverability and timing are unclear. | Verify persistent pause, automatic help dismissal and explicit notification resume separately. |

No unintended sending, privacy incident or inability to stop control is established by the supplied alpha records. The observed core-task blockers are therefore not relabelled as proven P0 incidents.

The project schedule must include owners, planned dates, dependencies and retest evidence for the actions above. These details are not inferred from the workbook.

## 5.8 Adjustments to Telemetry and Beta Testing

### Telemetry Adjustments

Existing technical telemetry is useful for diagnosing failures but does not automatically determine intended task completion.

| Evaluation need | Existing supporting data | Additional record needed |
|---|---|---|
| Successful selection | Usage, gesture outcome and technical duration. | Intended target, observed UI result and unwanted activations. |
| Successful scrolling | Gesture outcome and tracking information. | Requested direction, actual movement and screen type. |
| Message completion | Panel use, insertion outcome and prediction timing. | Final text, successful explicit send, corrections and assistance. |
| Tracking stability | Gaze availability, latency and frame/error information. | Known target, posture, glasses and viewing conditions. |
| Recovery usability | Supporting tracking/error events. | Prompt time, chosen path, recovery time and help required. |
| Reliability | Crash reports and eligible ANR session aggregation. | Receipt verification, reporting period, build and collection coverage. |

For beta sessions, assign a participant/session identifier and task identifier in the evaluation record, record task start and completion or abandonment, and link the relevant technical evidence where available.

Task identifiers and outcome recording are proposed evaluation improvements; full automatic task instrumentation is not claimed as already implemented.

Before using telemetry in the report:

1. Confirm event receipt from the distributed APK.
2. Confirm build attribution and collection settings.
3. Check that request and callback events are not double-counted.
4. Separate technical operation duration from user time on task.
5. Treat missing data as unknown rather than success.
6. Distinguish the implemented ANR process-session KPI from Crashlytics and Play metrics.

### Beta Procedure Adjustments

The detailed plan remains in [Beta Testing Plan](Beta-Testing-Plan).

The next execution should:

- Use a fixed APK/source reference and matching instructions.
- Verify fixes for blocked tutorial and unusable core interactions before repeating affected participant tasks.
- Standardize S2 rather than mixing music and map tasks.
- Separate initial setup assistance from assistance during gaze tasks.
- Record actual time, incorrect actions, retries, touch intervention and abandonment.
- Record how testing continues after a failed prerequisite.
- Use synthetic messages in a designated conversation.
- Test content scrolling and system gestures separately.
- Collect device, Android, keyboard, external-app version, glasses and broad viewing-condition information.
- Preserve failed attempts when fixes are distributed; add retests rather than replacing the originals.

The existing beta success targets remain prospective:

| Objective | Existing beta target |
|---|---|
| Independent onboarding | At least 80% complete setup within 15 minutes without live assistance. |
| Practical control | At least 80% successful selection trials and 80% successful scrolling trials without touch assistance; average unintended actions no more than one per five-minute block. |
| Messaging | At least 80% complete both scripted messages within 12 minutes without touch assistance after entering the conversation. |
| Recovery | At least 80% complete recovery within three minutes. |
| Stability | At least 90% of started sessions are reported crash-free. |

The alpha records are insufficient to evaluate these targets directly because the protocols differ and actual times, trial-level results and assistance details are missing.

Any change to targets or task definitions must be dated and explained. Targets must not be retrospectively lowered to classify the alpha outcomes as successful.

## 5.9 Overall Assessment

Alpha testing showed that participants valued NoTouch's cross-application, equipment-free interaction concept, and the broad recovery scenario was completed unaided by all four participants.

The main barriers were practical targeting accuracy, tutorial reliability and keyboard input. All four participants abandoned the messaging scenario, and no participant recorded unaided success for tutorial or clicking.

The next iteration should prioritize these core-task blockers, verify changes using the original failure conditions, and collect version-matched task and telemetry evidence. Current implementation changes are not presented as proven usability improvements until retesting is recorded.

# 6. Feature Evaluation
# 6.1 Clicking Evaluation
Trial 1
| # | Target | Position | Outcome (`success` / `timeout`) | Time (s) | Notes |
|---:|---|---|---|---:|---|
| 1 | Large | Center | success | 8.50 |  |
| 2 | Small | Center | success|2.97   |  |
| 3 | Large | Top left |success | 2.66  |  |
| 4 | Large | Top right | success| 4.59  |  |
| 5 | Large | Bottom left |success | 6.54  |  |
| 6 | Large | Bottom right |success |2.32   |  |
| 7 | Small | Top left | success| 13.34  |  |
| 8 | Small | Top right | timeout| 15.02  |  |
| 9 | Small | Bottom left |success|4.52    |  |
| 10 | Small | Bottom right |success| 12.93   |  |

Trial 2
| # | Target | Position | Outcome (`success` / `timeout`) | Time (s) | Notes |
|---:|---|---|---|---:|---|
| 1 | Large | Center | success | 4.03 |  |
| 2 | Small | Center | success| 4.67 |  |
| 3 | Large | Top left |success | 5.47  |  |
| 4 | Large | Top right | success| 4.45  |  |
| 5 | Large | Bottom left |success | 4.13  |  |
| 6 | Large | Bottom right |success | 3.99   |  |
| 7 | Small | Top left | success| 10.07  |  |
| 8 | Small | Top right | timeout| 15.02  |  |
| 9 | Small | Bottom left |success| 8.64   |  |
| 10 | Small | Bottom right |success| 8.69   |  |

Trial 3
| # | Target | Position | Outcome (`success` / `timeout`) | Time (s) | Notes |
|---:|---|---|---|---:|---|
| 1 | Large | Center | success | 6.67 |  |
| 2 | Small | Center | success| 13.96 |  |
| 3 | Large | Top left |success | 11.29  |  |
| 4 | Large | Top right | success| 4.56  |  |
| 5 | Large | Bottom left |success | 2.70  |  |
| 6 | Large | Bottom right |success |2.76   |  |
| 7 | Small | Top left | success| 11.83  |  |
| 8 | Small | Top right | timeout| 15.03  |  |
| 9 | Small | Bottom left |success| 5.29   |  |
| 10 | Small | Bottom right |success| 7.71   |  |

## Session summary

- Total attempts: 30 across 3 trials
- Successful selections: 27 / 30 (90%)
- Timeouts: 3 / 30 (10%)
- Fastest / slowest successful selection: 2.32 / 13.96 seconds
- Case 8 (small, top right) timed out in all 3 trials.
- Accidental selections or interruptions:
- General observations:

The chart compares recorded time by case across the three trials. Timeout entries are plotted at their recorded timer value (about 15 seconds) and marked with a diamond. Compare results descriptively; with one participant, treat them as a pilot rather than a general accuracy claim. This screen tests one target at a time, so it does not test choosing between nearby buttons.

## Takeaways

- **Target size:** Large targets averaged **4.98 s** across the 15 recorded attempts; small targets averaged **9.98 s**. The small top-right target timed out in all three trials, which raises the small-target average.
- **Screen location:** Center targets averaged **6.80 s**, compared with **7.65 s** for corner targets. The top corners were slower overall (**9.44 s**) than the bottom corners (**5.85 s**).
- **Case differences:** Large bottom-right was the fastest case on average (**3.02 s**). Small top-right was slowest, with **3/3 timeouts** at approximately 15 seconds.
- **Success:** 27 of 30 attempts succeeded (**90%**). All three timeouts were the small top-right case.
- **Interpretation:** These are descriptive averages from three trials, with timeout attempts counted at their recorded ~15-second limit. They suggest target size and position may affect selection time in this setup, especially for the small top-right target, but more participants and repeated trials are needed to tell whether the pattern generalizes.

## Selection time by case and trial

Each colored line represents one trial. Diamond markers denote timeouts.

<img width="900" height="520" alt="image" src="https://github.com/user-attachments/assets/fcd5a6ba-b2b5-472a-8b6b-a870e47e7c91" />


[eval-report]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/README.md
[eval-protocol]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/086e87a63e632e3136e4dd1ed94b929bd2300bdc/docs/evaluation/iteration3/protocol.json
[pre-run]: https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/086e87a63e632e3136e4dd1ed94b929bd2300bdc
[raw-data]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/raw/ANNA
[selection]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/analysis-inputs.json
[frozen]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/raw-inputs.sha256
[derived]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/derived
[figures]: https://github.com/snuhcs-course/swpp-2026-project-team-17//72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/figures
