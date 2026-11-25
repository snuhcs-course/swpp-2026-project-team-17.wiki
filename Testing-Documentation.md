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

# 5. Alpha & Beta Testing

To be completed in Iteration 5.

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
