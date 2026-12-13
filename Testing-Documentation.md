# Project: NoTouch
# Testing Documentation

## Table of Contents

- [1. Test Responsibility & Schedule](#1-test-responsibility--schedule)
- [2. Unit Testing and Integration Testing](#2-unit-testing-and-integration-testing)
- [3. AI Module Testing](#3-ai-module-testing)
- [4. Feature Evaluation](#4-feature-evaluation)
- [5. Acceptance Testing](#5-acceptance-testing)
- [6. Alpha & Beta Testing](#6-alpha--beta-testing)

This page records the testing plans, results and follow-up work for NoTouch. Results are tied to their reported builds and test conditions; historical results are not treated as validation of every later release.

Submitted criteria and original outcomes are retained. Changes to procedures or implementation are documented separately, together with the evidence still needed to verify them.

# 1. Test Responsibility & Schedule

The responsibilities below correspond to testing and evaluation documented on this page. Feature owners prepare and maintain the relevant tests; external participant identities are recorded with UAT and alpha results.

| Iteration / period | Component or activity | Responsible member | Responsibility |
|---|---|---|---|
| 3 | Initial gaze-pipeline evaluation | Anna | Define the evaluation protocol and thresholds, collect sessions, verify recordings, and report accuracy, stability and processing performance. |
| 3–4 | Setup and calibration | Gyulim | Review shared calibration tests, record build results, and document device observations and calibration follow-up checks. |
| 3–5 | Clicking | Josephine | Maintain dwell-selection tests, prepare clicking acceptance checks, and document target-selection outcomes and timing. |
| 4–5 | Scrolling acceptance testing and follow-up | Anna | Prepare directional-scrolling and negative scenarios; investigate horizontal page switching and document regression checks and device observations. |
| 4–5 | Text entry and AI assistance | Yoonseon | Verify implementation changes and error handling for writing assistance; support reproduction of text-entry failures. |
| 4–5 | Text-entry UAT preparation and reporting | Josephine | Maintain the text-entry acceptance cases and report composition, editing, candidate selection and explicit-send outcomes. |
| 4–5 | Recognition-loss recovery | Yoonseon | Check recovery prompts, dismissal timing and pause behaviour; document reported usability problems and follow-up changes. |
| 5 and final integration | Navigation and resume guidance | Anna | Verify system-navigation routing, scrolling regressions and recovery instructions; record automated checks and Samsung device observations. |
| 4–5 | UAT, alpha analysis and beta preparation | Feature owners jointly | Prepare version-matched scenarios, consolidate participant feedback, assign defects and retain evidence for retesting. |

The previously listed **retargeting-versus-baseline accuracy comparison was not executed** and is removed from the active responsibility table. No comparative result is claimed. Earlier unexecuted assignments are not presented as completed testing.

## Test execution and maintenance

The recorded automated checks were run manually against identified source versions. This page does not establish that the same checks run automatically on every push or pull request.

The maintenance policy for subsequent changes is:

- The author updates the relevant tests with the implementation; the reviewer checks both.
- Before integration, run the applicable JVM tests, debug build and Android lint. Run the Python evaluation tests when changing evaluation tools.
- Resolve introduced test failures and lint errors before merging. Record existing warnings and any unavailable checks.
- For gesture, camera or lifecycle changes, distinguish automated verification from physical-device validation.

A change with passing unit tests may still require a device retest. Participant results are retained when a fix is released; follow-up attempts are added rather than replacing earlier failures.

# 2. Unit Testing and Integration Testing

## Plan

Automated tests check deterministic logic and boundaries between components. Device tests assess behaviour that depends on the camera, Android permissions, accessibility services or another application's UI.

| Component | Framework and approach | Scope | Coverage status |
|---|---|---|---|
| Android logic | JUnit-based JVM tests through Gradle | Calibration fitting, input freshness, state transitions, dwell logic, scroll/navigation routing and coordinate delivery. | Numeric coverage target and measured percentage were not supplied. |
| Python gaze-evaluation tools | Python standard-library `unittest` | Recording validation, metrics, report generation and output handling. | Numeric coverage target and measured percentage were not supplied. |
| Android platform integration | Build/lint checks, selected emulator checks and physical-device observations | Permissions, accessibility gestures, camera behaviour, external-app interaction and recovery. | Scenario evidence is reported separately; it is not a code-coverage percentage. |

The documented suites use synthetic inputs and controlled callbacks to isolate logic. No mocking-library or code-coverage-tool configuration was supplied for these results.

Third-party camera/landmark internals and actual Android UI behaviour are not exercised by JVM tests. Generated code, library code and test utilities will need explicit exclusion rules when coverage measurement is configured.

**Coverage documentation remains incomplete:** component-level targets, a reproducible coverage command, measured results and a report screenshot are still required. No coverage percentage is inferred from test counts, and targets must not be assigned retrospectively to make existing results appear compliant.

## Setup and Calibration

**Owner:** Gyulim.

This contribution reports existing shared tests executed and reviewed for Iteration 3; the suites are not claimed as newly authored tests.

### Plan and implementation reference

The tests cover calibration fitting, input freshness, safe model replacement, cancellation and delivery of gaze coordinates to the tutorial.

| Reference | Value |
|---|---|
| Automated-test source | `main` at `fd387ccf785582c016793da30c5789e5153e9253` |
| Documentation branch | `setup-calibration-iter3` |
| Calibration method at this reference | Personal mapping from iris features to screen coordinates; MediaPipe itself is not retrained. |
| Replacement contract | Save an accepted calibration before activating it; retain the previous model when recalibration fails or is cancelled. |

These contracts describe the stated historical build. Later builds may have different calibration and persistence policies.

### GazeMathTest — 3 tests

| Test | What it checks |
|---|---|
| `recoversMappingAtUnseenPoint` | Fits synthetic anchors and predicts an unseen coordinate within tolerance; rejects a large face-position change and invalid input. |
| `rejectsStationaryEyesAndContradictoryCalibration` | Rejects insufficient eye variation and inconsistent calibration anchors. |
| `medianRejectsOutlier` | Reduces the effect of an extreme feature outlier using the median. |

### TrackerStateIntegrationTest — 10 tests

| Test | What it checks |
|---|---|
| `startingRecalibrationKeepsSelectedAndSavedModelsAndCancelsActions` | Retains the previous model and cancels pending actions when recalibration starts. |
| `successfulExplicitCalibrationSavesBeforeReplacingTheModel` | Saves calibration before making its model active. |
| `failedCalibrationKeepsPreviousModelsAndClearsCollection` | A rejected fit does not overwrite the previous model. |
| `cancelledOrInterruptedCalibrationCannotBeSavedByALateCallback` | A cancelled session cannot save through a delayed callback. |
| `supersededSessionCannotReplaceTheModelOrEndNewCollection` | An older session cannot overwrite or end a newer session. |
| `storageFailureKeepsPreviousModelAndClearsCollection` | A throwing save callback retains the previous model and exits collection. |
| `deliveryAndShutdownClearAllCoordinatesWithoutChangingSelectedModel` | Clears tracking coordinates without deleting the selected model. |
| `homeAndSettingsBlockGeneralControlsAndCancelPendingActions` | Blocks general controls in the home/settings state and cancels pending actions. |
| `homeCannotStartCalibrationWithMissingStaleOrFutureEyeFeatures` | Missing, stale and future-dated inputs cannot enable calibration. |
| `trackingShutdownCancelsCalibrationAndKeepsThePreviousModelAndSavedValues` | Stopping tracking cancels calibration and prevents delayed saves. |

### ScreenGazeIntegrationTest — 8 tests

These shared JVM integration tests cover the boundary between gaze estimation, calibration and the tutorial.

| Test | What it checks |
|---|---|
| `cameraPipelineDeliversTheSameFinalPointAndTimestampToTutorial` | Delivers the final coordinate and timestamp consistently to the tutorial. |
| `bridgeDoesNotPredictAgainOrUseRawOrCloudCandidateCoordinates` | Uses the final smoothed point without substituting another candidate. |
| `offscreenPointSurvivesDeliveryButCannotSelectTutorial` | Off-screen coordinates cannot activate the tutorial button. |
| `bridgePreservesInvalidQualityAndMissingPoints` | Invalid tracking quality, missing points and non-finite coordinates remain invalid. |
| `queuedCameraFramesAreNotMadeFreshByDeliveryTime` | Delayed delivery cannot make an old sample appear fresh. |
| `normalizedTargetsAndHitTestsUseTheSameDisplayAndInsetOffset` | Calibration targets and tutorial hit tests use consistent display coordinates. |
| `invalidCameraObservationResetsDwellAndRequiresAnotherFullSecond` | Closed, uncertain or lost eyes reset tutorial dwell. |
| `calibrationUsesFreshUnderlyingFeaturesWhenTheSelectedModelRejectsThePose` | Fresh features remain available for recalibration when the current model rejects the pose. |

### Commands and environment

Run from the Android repository root with JDK 17 and the Android SDK configured:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug --no-daemon --console=plain
```

The reported Windows host required process-local `JAVA_HOME` pointing to JDK 17 and `JAVA_TOOL_OPTIONS=-Djdk.net.unixdomain.tmpdir=Z:/notouch-nonexistent-socket-dir` to work around a Java loopback-socket error. That path must remain nonexistent. This is a host workaround, not an app requirement.

### Results — 2026-11-06

| Check | Actual result |
|---|---|
| Three setup/calibration-related suites listed above | 21 passed; 0 failures |
| Full project JVM suite at the stated reference, including those 21 tests | 92 passed across 11 suites; 0 failures, 0 errors, 0 skipped |
| Debug APK assembly | PASS |
| Android lint | 0 errors, 42 warnings |
| Setup/calibration code coverage | Not reported |

The 21 tests are included in the 92-test total. These counts are not added to counts from Anna's separate gaze-evaluation branch.

Evidence files reported in `docs/iteration3/evidence/`:

- `setup-calibration-gradle-2026-11-06.txt`
- `setup-calibration-junit-2026-11-06.csv`
- `setup-calibration-lint-2026-11-06.txt`

The JVM tests do not exercise real camera images, Android permission dialogs, actual disk-failure rollback or physical-device lifecycle behaviour. Synthetic coordinate tests do not establish real-world gaze accuracy. Preliminary device observations appear under UAT-01 in Section 5.

### Iteration 4 automated verification — v29

| Item | Recorded evidence |
|---|---|
| Source | `gaze-tracking-improvements` at `0b65352` |
| Implementation | Five-target iTracker branch |
| Full JVM suite | 126 tests; zero failures/errors |
| Build and lint | Completed successfully; detailed warning count not supplied here |
| Execution date | Not supplied in this summary |
| Evidence | `CalibrationAuditTest.kt`, other calibration/model tests, Gradle JUnit XML and `build-audit-v29-final.log` |

These are whole-application results, not 126 new calibration tests. Existing results were inspected for the documentation update; tests were not rerun solely to edit the Wiki.

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug -PtargetAbi=arm64-v8a --offline --no-daemon --console=plain
```

The CPU model smoke test checks loading and fixture behaviour. Synthetic tests check fitting and rejection logic; neither establishes gaze accuracy or physical-device usability.

Implementation details and evidence limits: [calibration audit v29](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/0b65352/docs/calibration-audit-v29.md).

See also [Design Documentation](Design-Documentation#327-calibration-and-gaze-accuracy--iteration-4).

## Clicking

### Plan — TutorialDwellTest

The documented suite contains nine tests for dwell timing, cancellation, sample validity and target bounds.

| Test | What it checks |
|---|---|
| `slowProcessingDoesNotExpireContinuousResultsBetweenFrames` | Slow processing between fresh samples does not incorrectly cancel continuous dwell. |
| `durationStartsWhenFirstValidResultArrivesNotWhenItWasCaptured` | Dwell timing starts when the first valid gaze result arrives. |
| `receiptGapStillExpiresEvenWhenCaptureTimestampsAreClose` | A long pause between received samples resets dwell, even if capture times are close. |
| `selectsOnlyAfterOneSecondOfFreshSamples` | Selection happens only after one second of fresh gaze samples on the button. |
| `leavingButtonOrInvalidGazeRestartsTheFullSecond` | Looking away or providing invalid gaze resets progress; a full dwell is then required. |
| `missingFramesExpireWithoutSelectingAndCannotBridgeAGap` | Missing samples cannot count toward dwell or bridge a gap to selection. |
| `rejectsStaleFutureAndRepeatedSamples` | Stale, future-dated or repeated samples are rejected. |
| `convertsNormalizedDisplayCoordinatesToActualButtonScreenBounds` | Normalized gaze coordinates are mapped to the button's screen bounds correctly. |
| `enlargedTutorialAcceptsTheEntireBoxIncludingPreviouslyExcludedEdges` | Enlarged tutorial bounds include the intended edge area. |

### Results and evidence boundary

The supplied contribution lists the tests but does not provide a separate dated execution result and commit for this nine-test suite. Its presence is not reported as an independently verified run.

Physical target-selection measurements are recorded in Section 4. They assess a different layer of behaviour from unit tests.

## Navigation and Recovery — Final Integration Follow-up

### Plan

Verify notification access, launcher app-list requests, separation of navigation targets from content-scroll bands, and accurate pause/resume guidance.

Regression checks cover production edge-bar routing, repeated-action prevention, launcher restrictions and existing interaction gates. Calibration, gaze processing and shared selection timing remain outside the change.

### Results — 2026-12-07

| Item | Result |
|---|---|
| Base | `64dd98370fb88e516eb97033ee950112bc690eef` |
| Integrated source | `378bba9b5278c0d042cde96dd8f7791c855aa449` |
| Full JVM suite | 300 passed; 0 failures/errors/skips |
| New navigation/recovery tests | 16, included in the 300-test total |
| Debug build | PASS, ARM64 |
| Lint | 0 errors, 62 warnings; the total matches the base |
| Environment | Windows, JDK 23, local Android SDK |

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug -PtargetAbi=arm64-v8a
```

The unchanged lint-warning total does not mean the warning set is identical: the report records two added warnings for the older-API inset fallback and two removed warnings.

An Android 17 Pixel Launcher emulator check exercised production action routing directly. Notifications opened and closed, the app list opened, content moved in the requested directions, and blocked contexts rejected actions. The temporary harness bypassed camera input and was removed before the final build.

Anna subsequently reported that the navigation build worked on **Samsung S23 Ultra, SM-S918N**. This is a qualitative owner check, not a completed NR-01–NR-19 or S1–S5 results sheet.

The tested feature commit was `1ad8f39338fcf81d1c7835adc424f8b177bebe23`; the integration report states that `378bba9` has the same source tree. The tested APK SHA-256 was:

`ac8cdc6dc46d13997c28a7a5772f2f7951de240cde6895438bb0862ab0d741dd`

The historical `FrameLifetimeTest` instrumentation test references a removed engine and was not run. This pre-existing issue remains separate from the passing JVM suite.

Evidence and pending device cases: [navigation/recovery report][navigation-report].

# 3. AI Module Testing

## Purpose and Development Context

This was NoTouch's **first quantitative evaluation of the basic gaze pipeline**, conducted in Iteration 3. Its purpose was to establish a reproducible baseline and identify which part of the system most needed improvement.

The baseline provided continuous, timely gaze estimates, while the measurements exposed systematic pointing errors. This gave the team a concrete direction: improve calibration and gaze mapping while preserving tracking responsiveness.

Later work introduced changes to the gaze model, calibration collection and review, and tracking continuity, as documented in the calibration follow-up and subsequent UAT sections. These changes are separate implementations; the baseline numbers below are not presented as measurements of the final application.

Camera-based gaze estimation is challenging because eye features, head position, viewing geometry and calibration all affect the screen mapping. In this experiment, systematic displacement was observed; the contribution of each possible cause was not isolated.

## Plan — Iteration 3 Baseline

### Pipeline and scope

The evaluated pipeline was:

**Front camera → MediaPipe Face Landmarker → iris/face features → personal nine-point calibration → exponential smoothing**

The measured output was the smoothed coordinate supplied to the application. Predictions were already clamped to the screen.

The experiment evaluates build `a8f08696afd3a550bd20c9d4c52fd657123fcdcb`. It does not directly measure clicking, scrolling, text entry or later gaze implementations.

### Frozen evaluation set

The committed case file is `docs/evaluation/iteration3/protocol.json`, [protocol 2.0.0][eval-protocol].

| Property | Definition |
|---|---|
| Cases | 32 uniquely identified target presentations |
| Target positions | 16 positions on a 4 × 4 grid |
| Normalized coordinates | X and Y each use 0.20, 0.40, 0.60 and 0.80 |
| Order | Serpentine pass from the top-left, followed by the reverse order |
| Per presentation | 1 s settling, excluded from spatial metrics, then 1.5 s measurement |
| Session duration | 80 s |

These are 32 predefined live presentation cases, not 32 unique coordinates or independent participants. The participant fixates on each displayed target, and camera-derived inputs are recorded during execution.

Cases and thresholds were committed in [`086e87a`][pre-run] on **2026-11-02 at 11:02 KST**, before the first included session at 11:55 KST.

Recorded inputs, selection and integrity evidence are preserved in:

- [`data/raw/ANNA/`][raw-data]
- [`analysis-inputs.json`][selection]
- [`raw-inputs.sha256`][frozen]

Submitted cases are retained. Additions must use new IDs and be documented.

### Ground truth and assertion method

The reference is the target's predefined screen coordinate. Anna performed the live sessions; labels were generated by the protocol rather than inferred from predictions.

Blind mode hides the pointer to reduce feedback-driven adjustment. Each session follows a fresh nine-point calibration in the same tracking run. Calibration snapshots are refitted to verify the active model, and evaluation targets differ from calibration targets.

No independent eye tracker measured actual eye direction. These are therefore **target-referenced errors**, which can include participant fixation error. Prior TA consultation about this methodology is not documented in the available record.

For each valid measurement sample:

`error = sqrt((predicted_x - target_x)^2 + (predicted_y - target_y)^2)`

Each axis is normalized by its own display dimension; this is not a percentage of the screen diagonal.

Attempts are assigned using frame-acceptance timestamps. Invalid attempts remain in availability accounting, and missing coordinates are never treated as zero error.

### Predeclared thresholds

| Criterion | Pass condition |
|---|---|
| Successful presentation | Complete; ≥10 valid samples; coverage ≥0.80; mean sample error ≤0.10 |
| Successful-presentation rate | ≥80% of all 32 planned presentations |
| p95 presentation error | ≤0.20; nearest-rank p95 of eligible presentation mean errors |
| Mean per-presentation jitter RMS | ≤0.05 |
| Tracking availability | ≥90% of measurement-phase processing attempts produce valid coordinates |
| Valid sample rate | ≥10 valid samples/s over the planned 48 s of measurement windows |
| p95 processing latency | ≤200 ms, including all run attempts with measured latency |

Technical eligibility for spatial summaries requires a complete presentation, ≥10 valid samples and coverage ≥0.50. Eligibility is not success. The p95-error and jitter criteria require at least 26/32 eligible presentations.

Jitter is the RMS spread around each presentation's mean coordinate. Signed bias and clamping frequency are additional diagnostics.

A session passes only if all six session-level criteria pass. Incomplete runs cannot pass, and integrity failures or logging loss prevent a valid passing verdict. Comparisons use unrounded values.

### Settings and reproduction

| Setting | Value |
|---|---|
| Evaluated build | `a8f08696afd3a550bd20c9d4c52fd657123fcdcb`, clean |
| Pipeline | `home_screen_candidate`, based on `30be1cf` |
| Landmark model | MediaPipe Face Landmarker float16 v1; Tasks Vision 0.10.26 |
| Camera library | CameraX 1.4.2 |
| Calibration | Personal nine-point `GazeModel`, fitted independently for each session |
| Filtering / cadence | Exponential smoothing factor 0.28; minimum accepted-frame interval 66 ms |
| Protocol / log schema | 2.0.0 / 3 |
| Device | Samsung SM-S918N, Android 16, 1080 × 2316 px, portrait |
| Declared conditions | 40 cm; indoors with good lighting; contact lenses |
| Analysis environment | Windows; Python 3.14.6; matplotlib 3.11.2 |
| Replay environment | JDK 17/21 and Android SDK 35 |
| LLM prompt / decoding parameters | Not applicable |

Session metadata contains the model asset hash and display configuration; `model_snapshot.json` preserves calibration inputs and parameters.

Use the [evaluation snapshot][eval-report] at `72411ec35d5d6e9547c322de3d7a14e65812b82e`. From its repository root:

```powershell
python -m pip install -r tools/gaze_eval/requirements-plot.txt
python tools/gaze_eval/gaze_eval_data.py verify docs/evaluation/iteration3/data/raw
python tools/gaze_eval/gaze_eval_data.py check-frozen docs/evaluation/iteration3/data/raw docs/evaluation/iteration3/data/raw-inputs.sha256
.\gradlew.bat :app:testDebugUnitTest --tests dev.gazedot.EvaluationReplayRunner -PgazeReplaySession=docs/evaluation/iteration3/data/raw -PgazeReplayOut=docs/evaluation/iteration3/data/derived/replay
python -B tools/gaze_eval/analyze_gaze_eval.py docs/evaluation/iteration3/data/raw --out docs/evaluation/iteration3/data/derived --selection docs/evaluation/iteration3/data/analysis-inputs.json --source-label "ANNA S1 + S3, build a8f08696afd3a550bd20c9d4c52fd657123fcdcb, selection analysis-inputs.json"
Get-Content docs/evaluation/iteration3/data/derived/report.md
```

Replay checks the numerical model and smoothing from recorded inputs; it does not rerun camera capture or landmark detection. Plotting and diagnostic commands are in the full report.

Future collections must record the build and conditions, use fresh calibration, preserve all recordings and identify exclusions. Different builds or protocols are analyzed separately.

## Results — 2026-11-02

Both sessions were complete and used independent calibrations. Their recorded labels remain **ANNA / S1** and **ANNA / S3**.

| Session | Successful /32 | Mean error | p95 error | Jitter | Availability | Valid/s | p95 latency | Verdict |
|---|---|---|---|---|---|---|---|---|
| S1 `afe0cec4` | 2; 6.25% — FAIL | 0.250 | 0.381 — FAIL | 0.0450 — PASS | 100.0% — PASS | 11.56 — PASS | 59.1 ms — PASS | **NOT_MET** |
| S3 `5333a1c9` | 1; 3.13% — FAIL | 0.252 | 0.385 — FAIL | 0.0472 — PASS | 99.8% — PASS | 11.48 — PASS | 57.7 ms — PASS | **NOT_MET** |

Error and jitter use normalized units. Mean error is diagnostic. Overall, **3/64 presentations succeeded (4.7%)**; session p95 values are not averaged.

All presentations were technically eligible. Checksums passed, no logging loss was reported, and replay reproduced all 925 and 923 processed attempts exactly.

An earlier run, `eval-20261102T025300Z-a459e68a`, was interrupted with Back after approximately 10 seconds and excluded for incompleteness. The selection manifest records that exclusion. Pilot data are excluded.

Detailed outputs: [`sessions.csv`, `presentations.csv` and `summary.json`][derived].

### Figures

**S1 — target positions and presentation error**

<img width="450" alt="S1 target and mean gaze positions" src="https://github.com/user-attachments/assets/c3ee0b2c-2f54-4c91-acb4-66b0596fd324" />
<img width="450" alt="S1 target error by pass" src="https://github.com/user-attachments/assets/cee6cdbd-2fc9-4078-866d-64c12e41f811" />

**S3 — target positions and presentation error**

<img width="450" alt="S3 target and mean gaze positions" src="https://github.com/user-attachments/assets/39259dba-36fa-4941-a7a4-d1ef5aa532ba" />
<img width="450" alt="S3 target error by pass" src="https://github.com/user-attachments/assets/f941a235-9663-4d70-8215-f96a6eb9e2a9" />

Crosses mark targets; circles show mean estimates, weighting both presentations equally. Bars show mean individual-sample error, so opposite offsets cannot cancel in the error calculation. Full files are in the [figures directory][figures].

### Findings and development implications

| Finding | Evidence | Implication |
|---|---|---|
| Tracking was continuous and responsive. | Availability, sample rate, latency and jitter passed in both sessions, although jitter and sample rate had limited margins. | The baseline established a usable processing path for further development. |
| Error was mainly systematic displacement. | Vertical bias was −0.208 and −0.206, approximately 480 px upward. Target-to-centroid distances were close to mean sample errors. | Calibration and coordinate mapping deserved priority over additional smoothing alone. |
| Vertical range was compressed. | Targets at Y = 0.20–0.80 produced row means around 0.07–0.51 and 0.12–0.50; bottom-row errors were larger. | Screen-region coverage needed explicit evaluation. |
| Results varied between calibrations and passes. | Horizontal bias changed from +0.103 to −0.061. Pass 2 was worse for 15/16 and 13/16 targets. | Later checks needed controlled calibration and separation of order/time effects. |
| Clamping affected interpretation. | 21.6% and 11.6% of valid samples were clamped. | Bounded output did not establish the absence of underlying overshoot. |

The baseline **did not meet the accuracy targets**, but it provided a reproducible diagnosis and a reference for subsequent development. The team then worked on alternative calibration procedures, a later iTracker-based branch, calibration-quality checks, target review/remeasurement and tracking continuity.

Those implementation changes are documented elsewhere on this page. Their effectiveness must be assessed using their own data; this first experiment neither validates nor invalidates the final application.

### Evidence limits and subsequent evaluation

The baseline covers one participant, one phone and two sessions. Actual eye direction was not independently measured, processing latency excludes physical eye-to-display delay, and reversed presentation order is confounded with elapsed time.

Later feature measurements and UAT/alpha findings provide additional evidence about practical use. They are not interchangeable with this target-error protocol. A matched baseline-versus-retargeting comparison was not completed.

Online text-prediction quality is addressed in the prospective Beta plan. No completed human-rated prediction-quality dataset is reported here.

# 4. Feature Evaluation

## 4.1 Clicking Evaluation

### Procedure and scope

This pilot tested one target at a time at five screen locations, using large and small targets. Ten cases were repeated across three trials, producing 30 attempts.

Recorded outcomes were `success` or `timeout`; timeout entries ended at approximately 15 seconds. The exact test date, APK/commit, device, participant identity, target dimensions and predeclared overall pass threshold were not supplied with this table.

These results describe target acquisition in this setup. They do not test choosing between neighbouring buttons and do not establish the five-second UAT clicking criterion.

### Recorded results

Each cell contains **outcome / time in seconds**.

| Case | Target size | Position | Trial 1 | Trial 2 | Trial 3 |
|---:|---|---|---|---|---|
| 1 | Large | Center | Success / 8.50 | Success / 4.03 | Success / 6.67 |
| 2 | Small | Center | Success / 2.97 | Success / 4.67 | Success / 13.96 |
| 3 | Large | Top left | Success / 2.66 | Success / 5.47 | Success / 11.29 |
| 4 | Large | Top right | Success / 4.59 | Success / 4.45 | Success / 4.56 |
| 5 | Large | Bottom left | Success / 6.54 | Success / 4.13 | Success / 2.70 |
| 6 | Large | Bottom right | Success / 2.32 | Success / 3.99 | Success / 2.76 |
| 7 | Small | Top left | Success / 13.34 | Success / 10.07 | Success / 11.83 |
| 8 | Small | Top right | Timeout / 15.02 | Timeout / 15.02 | Timeout / 15.03 |
| 9 | Small | Bottom left | Success / 4.52 | Success / 8.64 | Success / 5.29 |
| 10 | Small | Bottom right | Success / 12.93 | Success / 8.69 | Success / 7.71 |

### Session summary

| Measure | Result |
|---|---|
| Attempts | 30 across 3 trials |
| Successful selections | 27/30, 90% |
| Timeouts | 3/30, 10% |
| Fastest / slowest successful selection | 2.32 / 13.96 s |
| Repeated failure | Small top-right target timed out in all three trials |
| Accidental selections or interruptions | Not recorded in the supplied summary |
| Additional general observations | Not supplied |

### Interpretation

| Comparison | Recorded pattern |
|---|---|
| Target size | Large targets averaged 4.98 s; small targets averaged 9.98 s. |
| Screen location | Center targets averaged 6.80 s; corner targets averaged 7.65 s. |
| Corner location | Top corners averaged 9.44 s; bottom corners averaged 5.85 s. |
| Fastest case | Large bottom-right, 3.02 s on average. |
| Slowest case | Small top-right, three timeouts at approximately 15 s. |

These descriptive averages include timeout attempts at their recorded timer values. They are not averages of successful completion time alone.

The pilot suggests that size and position may affect acquisition time, particularly for the small top-right target. With one participant and three trials, the pattern cannot be generalized to other users or treated as a gaze-accuracy estimate.

### Selection time by case and trial

Each coloured line represents one trial. Diamond markers denote timeouts.

<img width="900" height="520" alt="Clicking selection time by case across three trials; diamonds indicate timeouts" src="https://github.com/user-attachments/assets/fcd5a6ba-b2b5-472a-8b6b-a870e47e7c91" />

## 4.2 Scrolling Evaluation

### Procedure and scope

Anna conducted a physical-device pilot on a **Samsung Galaxy S23 Ultra (SM-S918N)** to check directional scrolling, horizontal page switching and stopping behaviour.

The evaluation included **12 directional attempts**: four tasks repeated across three rounds. Three additional negative trials checked for unintended actions while looking at the neutral area.

Vertical scrolling was tested in a long list positioned away from its boundaries. Horizontal movement was tested on the Samsung home screen with an adjacent page available in the requested direction.

Calibration was completed before testing. Manual screen preparation between attempts was permitted and excluded from task time; touch assistance during an attempt would count as a failure.

### Cases and success criteria

| Case | Task | Success criterion |
|---|---|---|
| SC-01 — Down | Look at the lower scroll band to reveal later list items. | Correct movement begins within 10 seconds, without wrong-direction movement, accidental clicks or touch assistance. |
| SC-02 — Up | Look at the upper scroll band to reveal earlier list items. | Correct movement begins within 10 seconds, without wrong-direction movement, accidental clicks or touch assistance. |
| SC-03 — Right | Look at the right scroll band to move to the adjacent home-screen page. | The intended page transition completes within 10 seconds and remains on the new page, without accidental actions or touch assistance. |
| SC-04 — Left | Look at the left scroll band to move to the adjacent home-screen page. | The intended page transition completes within 10 seconds and remains on the new page, without accidental actions or touch assistance. |

After each directional action, the tester returned her gaze to the neutral area. The procedure allowed up to one second for an ongoing gesture to finish, followed by a two-second observation window with no new scrolling.

An attempt was classified as **Timeout** if the intended result did not occur within 10 seconds, or **Failed** if an incorrect action, accidental click or touch intervention occurred.

### Directional results

| Case | Round 1 | Round 2 | Round 3 | Successful attempts | Timeouts / failures | Stopping check |
|---|---|---|---|---:|---|---|
| SC-01 — Down | Success | Success | Success | 3/3 | 0 / 0 | Passed in all rounds |
| SC-02 — Up | Success | Success | Success | 3/3 | 0 / 0 | Passed in all rounds |
| SC-03 — Right | Success | Success | Success | 3/3 | 0 / 0 | Passed in all rounds |
| SC-04 — Left | Success | Success | Success | 3/3 | 0 / 0 | Passed in all rounds |
| **Total** | | | | **12/12 (100%)** | **0 / 0** | **12/12 passed** |

The tester reported that all directional tasks completed within the specified time limit. No wrong-direction movement, accidental clicks or unwanted repeated scrolling were observed.

### Negative scenarios

For each negative trial, the tester looked at the neutral central area for five seconds with tracking active and blinked naturally. The expected result was no scrolling or accidental selection.

| Trial | Unwanted scrolling | Accidental clicks | Result |
|---|---|---|---|
| N1 | None observed | None observed | Pass |
| N2 | None observed | None observed | Pass |
| N3 | None observed | None observed | Pass |

### Session summary and interpretation

| Measure | Reported result |
|---|---|
| Directional task success | 12/12, 100% |
| Completion within the 10-second limit | 12/12 |
| Timeouts / failed directional attempts | 0 / 0 |
| Successful stopping checks | 12/12 |
| Negative trials passed | 3/3 |
| Unintended scrolling or accidental clicks | None observed |

The pilot supports successful four-direction control and stopping behaviour in the tested list and launcher. Horizontal page transitions completed rather than moving partially and returning to the original page.

Results are based on the tester's observations. Individual timings were not supplied, so no mean, median or latency distribution is reported. The exact APK/commit, test date, list application and viewing conditions were not included in the result submission.

This is a single-participant pilot on one device. It does not establish compatibility with every application or launcher, performance across users, or completion of the historical wink-based UAT scrolling protocol.

# 5. Acceptance Testing

## Heuristic Evaluation Reflection

Iteration 3 HE identified problems with tracking feedback, calibration, recovery and interaction guidance. These findings informed the Iteration 4 work.

| HE finding and impact | Proposed Iteration 4 action |
|---|---|
| **Unclear tracking status.** Users could not distinguish lost tracking, unavailable input and paused controls. | Show distinguishable states and explain pointer disappearance. Separate camera operation from readiness for gaze interaction. |
| **Fragile calibration.** Repeated attempts and strict positioning reduced confidence. | Improve distance, lighting and posture guidance; evaluate alternative calibration procedures and tolerance to movement. Assess completion separately from pointing accuracy. |
| **Weak recovery support.** Users did not know how to regain control. | Provide actionable messages, retry/recalibration options and clear rest/resume instructions, including recovery when gaze is unavailable. |
| **Lengthy, blocking tutorial.** Difficult tasks and unclear completion feedback prevented progress. | Shorten instructions, show progress, investigate selection bottlenecks and provide clear retry/help options. |
| **Poor instruction visibility.** Small text and bottom-screen messages were difficult to read. | Enlarge essential guidance and position controls clear of system navigation; check different screen heights. |
| **Unreliable wink recognition.** Intended gestures were missed and mode control was unpredictable. | Test deliberate winks separately from ordinary blinking, measure false activations and consider an alternative control. |

Source: [Iteration 3 HE feedback](https://docs.google.com/spreadsheets/d/1iMfJL5WVceoqJtrxSlWqoYV7PUD6TopICA9SSdY3OY4/edit).

Implementation responses and their verification status are recorded in the Cycle 2 and alpha follow-up sections. A proposed action is not automatically a verified fix.

## Plan — Iteration 3

The existing UAT-01–03 criteria are retained below. Text-entry and text-assistance cases are summarized from the [UAT workbook](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit?gid=351641391#gid=351641391).

The **Tester / owner** column identifies the feature owner responsible for preparation and reporting. External testers are identified with each result cycle.

### UAT-01 — Setup and calibration

**User story:** As a user, I want to grant permissions, start tracking and calibrate the pointer so that I can begin using gaze controls and recalibrate when needed.

**Tester / owner:** Gyulim.

| Criteria | Definition |
|---|---|
| Normal | Granting overlay and camera permissions permits tracking startup. With tracking running and fresh eye features available, following nine targets completes calibration and opens the tutorial. Recalibration can complete, and the app remains usable after restarting. Compatible saved-model reuse must be checked separately from startup. |
| Negative | Missing required tracking permissions must block tracking. Cancelled, interrupted or failed recalibration must not replace the previous model or report false completion. Stale or invalid gaze input must not advance selection. |
| Performance | Record startup/calibration duration, retries and failures. No timing verdict is assigned without durations. Calibration completion alone does not establish pointing accuracy. |

**Test 1 — Normal:** Grant overlay and camera permissions, start tracking and follow all nine calibration targets. Confirm completion and tutorial availability. Recalibrate, then close/reopen the app and restart tracking. Check compatible saved-model reuse separately before another calibration. Record outcomes, durations, retries and pointing observations. Enable accessibility separately for global interaction.

**Test 2 — Negative:** Deny a required tracking permission, confirm tracking is blocked, then grant and retry. With an existing calibration, start another collection and cancel it; separately interrupt collection by stopping tracking. Confirm that no successful replacement is reported and the previous model is retained. Record scenarios separately. Rejected fits and stale/invalid inputs are also covered by automated tests.

### UAT-02 — Clicking

**User story:** As a user, I want to select an intended button by holding my gaze on it so that I can activate a control without touching the screen.

**Tester / owner:** Josephine.

| Criteria | Definition |
|---|---|
| Normal | The intended button activates exactly once within 5 s of the start cue. No additional activation occurs during the following 2 s after looking away. At least **16/20 trials** must satisfy both conditions. |
| Negative | A 0.5 s glance followed by 2 s looking away must not activate the button. Require **0 unwanted activations in 10 trials**. |

**Test 1 — Normal:** Complete calibration, turn scroll mode OFF and display the counter button. Record the initial count. At GO, look at the button until activation or the 5 s deadline; then look at the neutral mark for 2 s. Record counter change, time and unintended actions. Repeat 20 times, looking away between trials to release the previous selection.

**Test 2 — Negative:** With tracking and controls active and scroll mode OFF, record the count, look at the button for 0.5 s using timed cues, then at the neutral mark for 2 s. Record any increment, including delayed activation. Repeat 10 times.

### UAT-03 — Scrolling

**User story:** As a user, I want to enable scrolling, move content in the intended direction and turn scrolling off so that I can navigate a page without touching the screen.

**Tester / owner:** Anna.

| Criteria | Definition |
|---|---|
| Normal | Starting with scroll mode OFF, enable it and begin actual movement in the requested direction within 5 s of GO. After the stop cue, turn the mode OFF within 3 s. Allow 1 s for an ongoing animation, then require no movement for 2 s. Wrong-direction movement or unintended activation fails the trial. Require **≥8/10 successful UP trials and ≥8/10 successful DOWN trials**. |
| Negative | With tracking and controls active but scroll mode OFF, looking toward upper/lower regions and ordinary single bilateral blinks must not enable scrolling or move the list. Require **0 unexpected mode activations and 0 movements in 10 trials**. |

**Test 1 — Normal:** Position the list away from its boundaries. Alternate DOWN and UP for 20 trials. At GO, wink to enable scrolling and look at the requested region. At the stop cue, return to neutral and wink to disable it. Record mode changes, first movement time, direction and movement during the quiet window. Reset the list only between trials. DOWN means increasing scroll position/revealing later items.

**Test 2 — Negative:** Keep scroll mode OFF and the list away from boundaries. Conduct five upper-region and five lower-region trials, each lasting 5 s. Do not intentionally wink or double-blink. Record any mode activation or actual movement.

### UAT-04 — Text entry

**User story:** As a person with limited hand or arm mobility, I want to compose and edit messages using my gaze, so that I can ask my friend to change our meeting time without typing by hand.

**Tester / owner:** Josephine.

| Criteria | Definition |
|---|---|
| Normal | A frequent phrase appends once without replacing existing text. Direct input produces the intended message; editing changes only the intended part. An AI continuation produces the intended completed message. Sending occurs once and only after explicit Send selection. |
| Negative | A 0.5 s glance at an unintended phrase card followed by 2 s looking away inserts nothing and leaves the draft unchanged. |

**Test 1 — Normal:** Execute workbook Text-entry steps 1–4 and 6 with their prepared states: open `NoTouch로 작성`, select a frequent phrase, compose through `직접 입력하기`, edit `내일 오후 3시` to `내일 오후 4시`, select a continuation for `내일 오후 4시에 만`, then review and explicitly send. Check each outcome separately and reset the draft when required by the next case.

**Test 2 — Negative:** On the frequent-phrase screen, glance at an unintended card for 0.5 s, then look away for 2 s. Verify that no phrase is inserted and the draft is unchanged.

### UAT-05 — Assisting interaction

**Recorded scope:** The current workbook covers AI-assisted text completion within the text-entry flow.

**Tester / owner:** Yoonseon.

| Item | Definition |
|---|---|
| Recorded criterion | With continuation candidates visible for a prepared draft, selecting the intended candidate produces the intended finalized message. |
| Source test | Text-entry step 4: prepare `내일 오후 4시에 만`, select the intended continuation and compare the result with the intended message. |
| Coverage boundary | No separate cases establish general assisted actions, cancellation or stale-screen handling. This is a cross-reference to text entry, not another executed test. |

The supplied version does not retain a separate full user-story statement for UAT-05. Recovering the submitted Iteration 3 wording is a documentation follow-up; a new story must not be invented retrospectively. Standalone broader-assistance cases remain unverified.

### Execution and versioning rules

The workbook separates Onboarding and Calibration and adds Tutorial and Recovery blocks. AI continuation selection is counted once under Text entry.

Record all attempted trials, including failures and interruptions; keep unstarted trials separate. An unavailable input stream cannot establish a successful negative test. Use counter changes and actual movement, not gesture dispatch alone.

Keep automatic records and human observations separately, linked by trial IDs and video timestamps where available. Report success, unwanted actions and task times.

The original plan describes nine-point calibration and wink-based scrolling. Later builds introduced different calibration and edge-bar interaction. Their revised execution procedures must be identified separately; historical stories, thresholds and results remain intact.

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

## Cycle 1 UAT Results — Iteration 4

### Test record

| Item | Recorded information |
|---|---|
| Date | 2026-11-16 |
| Tester 1 | Kim, Jae Min |
| Tester 2 | Jinhyeok Yang |
| Device | S23, as listed by both testers |
| Checks | 55 relevant checks per tester |
| Companion analysis | `team17_iter4_uat_analysis.pdf` |
| Exact APK/source commit | Not recorded in this summary |

Sources: [Tester 1 sheet](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit?gid=694894789#gid=694894789) and [Tester 2 sheet](https://docs.google.com/spreadsheets/d/16JfrzlziJdIhAqZH4Fbq10mdSylyT8FmrWpruvUVfX0/edit?gid=936484165#gid=936484165).

**A = Accepted; R = Rejected; U = unverified.** Unverified includes Not Tested entries and one blank text-entry result per tester. The GPS example and reference-template sheet are excluded; historical comments are not counted as new runs.

### Recorded results

| Area | Tester 1: A / R / U | Tester 2: A / R / U |
|---|---|---|
| Onboarding | 13 / 0 / 0 | 5 / 0 / 8 |
| Tutorial | 5 / 0 / 0 | 3 / 2 / 0 |
| Scrolling | 5 / 1 / 0 | 3 / 2 / 1 |
| Clicking | 1 / 0 / 7 | 0 / 1 / 7 |
| Text entry | 0 / 0 / 6 | 0 / 1 / 5 |
| Calibration | 0 / 0 / 8 | 0 / 0 / 8 |
| Recovery | 0 / 0 / 9 | 0 / 0 / 9 |
| **Total** | **24 / 1 / 30** | **11 / 6 / 38** |

### Acceptance interpretation

| Status | Evidence |
|---|---|
| **Supported by accepted checks** | Both testers accepted the initial home state, accessibility guidance, eye-detection gating, setup cancellation and blocking calibration without eye input. Both accepted entry to clicking practice, tutorial scroll activation/completion and deliberate scroll-mode entry/exit with cursor changes. |
| **Not met consistently** | Tester 1 rejected horizontal scrolling. Tester 2 rejected vertical scrolling, ordinary-blink safety, the calibration-to-tutorial transition, tutorial selection, repeated-click behaviour and the text-entry entry point. |
| **Not established** | The records do not establish the 16/20 clicking threshold, repeated scrolling thresholds or negative-trial targets. Most clicking safety checks, composing/editing/sending, and separate calibration/recovery cases remain unverified. |

Accepted steps do not establish an overall user-story pass. Pre-granted permissions also limited Tester 2's first-time setup coverage.

### Findings and follow-up

| Finding | Follow-up |
|---|---|
| Target selection and mode control were inconsistent. | Reproduce directional scrolling, ordinary blinking versus deliberate winks, calibration-to-tutorial transitions and unwanted activations. |
| State and instructions were unclear. | Improve camera-start/stop wording, tutorial instructions and completion indicators; verify layout on shorter screens. |
| Missing controls and failed prerequisites blocked testing. | Check the exact APK against the sheet, prepare practice controls and permission states, and record blocked steps, retries and assistance. |

A tester reported difficulty while wearing glasses, but the records do not establish glasses as the cause. Comments about shorter screens motivate testing; they do not prove multiple device sizes were tested.

**Assessment:** basic setup and deliberate mode switching had supporting evidence, while reliable end-to-end hands-free interaction remained unestablished. Follow-up testing should group checks into core flows within 45 minutes and retain original criteria and Cycle 1 records.

## Calibration Follow-up — Iteration 4, v29

This supplementary follow-up does not replace UAT-01.

**User story:** As a user who operates the phone with gaze, I want calibration to detect unusable estimates and explain failure, so that I can retry instead of receiving an unstable pointer without guidance.

**Expected behaviour:** Given active tracking and valid eye input, following the targets activates a mapping only after quality checks pass. Otherwise, the app explains failure and retains any previous valid session mapping.

| ID | Procedure and expected outcome | Evidence |
|---|---|---|
| CAL4-01 | Complete five targets under stable viewing; record time, retries and acceptance/rejection. | Physical v29 test pending. |
| CAL4-02 | Supply unstable fixation samples; reject candidates exceeding quality limits. | Synthetic regression passes; device check pending. |
| CAL4-03 | Induce recalibration failure after a successful session; retain the previous mapping and explain rejection. | Implemented; physical recovery check pending. |
| CAL4-04 | Run the six-second diagnostic after failure without a mapping; report raw output without invented mapped accuracy. | Automated diagnostic coverage; device check pending. |
| CAL4-05 | Compare raw, unclipped mapped and filtered variation during a fixed-target trial. | Instrumentation implemented; S23 recording pending. |
| CAL4-06 | Evaluate separate targets after calibration under fixed conditions with the pointer hidden. | Planned; no independent accuracy results claimed. |

The Cycle 1 workbook's eight Calibration cases are Not Tested in both sheets. Their nine-point and saved-model expectations must be matched to the tested build before reuse.

Earlier qualitative setup reports do not establish a v29 pass. Reports of pointer jumps and missing output motivated diagnostics but remained unresolved at device-evidence level.

| Limitation | Next step |
|---|---|
| Raw iTracker noise and calibration amplification have not been isolated on the affected S23. | Collect raw/mapped traces and locate the earliest unstable stage. |
| MediaPipe crop geometry differs from the model's original training detector. | Treat domain mismatch as an unvalidated explanation. |
| Validation at calibration targets does not establish accuracy elsewhere. | Use independent targets and repeated controlled sessions. |
| Stricter rejection gates can increase retries without improving the underlying estimator. | Record rejected attempts and task usability, not only accepted fits. |
| Head-motion compensation, small-button accuracy and cross-session reuse remain unverified. | Evaluate each capability on an identified build. |

## Cycle 2 UAT Results — Iteration 5

### Purpose and setup

Cycle 2 assessed whether users could complete the documented flows and whether calibration translated into practical hands-free interaction.

| Item | Information |
|---|---|
| Completed sheet | `Tester 1` |
| Participant | UAT-C2-P1 |
| Date | 2026-11-23 |
| Device | Samsung Galaxy S23 |
| Relevant checks | 55 |
| Exact APK/source commit | Not supplied in this summary |

The GPS example is excluded. `UAT Document` and `Tester2` contain no completed results and are not counted as additional sessions.

### Scenarios and criteria

Detailed Given/When/Then conditions remain in the submitted workbook.

| Area | Checks | Main criterion |
|---|---:|---|
| Onboarding | 13 | Guide setup, handle refusal/retry and enable calibration only when prerequisites are available. |
| Tutorial | 5 | Complete click/scroll practice using the documented interaction. |
| Scrolling | 6 | Move in the intended direction, stop safely and avoid unintended actions from blinking or lost input. |
| Clicking | 8 | Select through sustained gaze and prevent interrupted, brief-glance, repeated and paused-control activations. |
| Text entry | 6 | Compose/edit, apply phrases or continuations and send only through explicit selection. |
| Calibration | 8 | Complete, repeat and cancel safely; check reuse and large-target pointing. |
| Recovery | 9 | Show timely recognition-loss help and support troubleshooting and pause/resume. |

The quantitative criteria included:

| Criterion | Required outcome |
|---|---|
| Clicking | ≥16/20 trials: one intended activation within 5 s and no additional activation during 2 s looking away. |
| Brief-glance safety | Zero unwanted activations in ten 0.5 s glance / 2 s look-away trials. |
| Large-target pointing | All five target regions reached for ≥1 continuous second during each 3 s fixation. |
| Recognition-loss help | Appears after approximately 20 s of continuous eligible loss, not earlier. |

Trial-level clicking data, target-region measurements and actual prompt timings were not supplied. Checklist acceptance is therefore distinguished from measured threshold achievement.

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

**33/55 checks, or 60%, were marked Accepted.** This is checklist acceptance, not gaze accuracy or end-to-end task completion.

The participant reported that inaccurate control made later checks difficult. Original rejections remain recorded, but they are not all interpreted as independently reproduced feature defects.

### Key findings

| Finding | Evidence and interpretation | Follow-up |
|---|---|---|
| Calibration completion did not establish practical accuracy. | All eight calibration checks were accepted, while clicking and text entry were rejected. Repeated calibration did not provide sufficiently accurate control. | Test independent targets, small controls and keyboard keys separately. |
| Failed prerequisites affected downstream tasks. | Five scrolling, eight clicking and six text-entry checks were rejected. | Distinguish attempted failure from inability to proceed. |
| Tutorial expectations differed from behaviour. | A step progressed without the expected wink. | Match new execution instructions to the build while preserving historical criteria. |
| Feedback was difficult to read. | Eye-detection onboarding was accepted but rated 2/5; status changes moved the UI. Recovery text disappeared too quickly. | Verify stable layout and readable transitions. |
| Recovery timing conflicted with user intent. | Pause/resume checks were rejected; recovery could occur before the participant selected rest. | Test automatic help dismissal separately from explicit pause and resume. |
| Calibration reuse remained ambiguous. | Reopen/reuse was accepted without evidence of full process termination or persistent loading. | Test activity reopening, service restart and process restart separately. |

### Changes since Cycle 1

| Area | Additional evidence |
|---|---|
| Onboarding | All Cycle 2 checks were accepted; readability concerns remained. |
| Calibration | Eight checks gained recorded acceptance, but practical selection remained difficult. |
| Tutorial and scrolling | Procedure mismatches and control difficulties persisted. |
| Clicking and text entry | Reliable practical performance remained unestablished. |
| Recovery | Seven checks were accepted; pause/resume problems became clearer. |

Cycle 1 had two participants; Cycle 2 had one completed sheet. Participants and conditions were not matched, so acceptance percentages are not a controlled before/after comparison.

### Improvements implemented after UAT

| Area | Change | Intended effect |
|---|---|---|
| Calibration | Expanded five-target collection to nine targets; added result review, single-target remeasurement and restart. | Improve coverage and repeat problematic measurements. |
| Sampling | Delayed collection until target presentation and used time-separated observations. | Reduce pre-target and closely clustered samples. |
| Tracking continuity | Revised stabilization and retained recent filter history across brief interruptions while blocking invalid actions. | Reduce abrupt pointer changes. |
| Scrolling | Extended edge bars to four directions and moved the lower bar above system navigation. | Support horizontal movement and reduce conflicts. |
| Tutorial | Revised instructions, directional feedback, exit controls and completion/skip distinction. | Align learning with implementation. |
| Home feedback | Fixed the live status-area height. | Prevent surrounding layout movement. |
| Recovery | Added a two-second stable-tracking interval before dismissing help. | Allow more time to read and choose. |
| Text assistance | Added automatic opening in supported messaging apps, reopening and access from other eligible fields. | Improve access to writing assistance. |
| Telemetry | Added usage, timing, crash and ANR-related instrumentation. | Support diagnosis and release evaluation. |

These are implementation changes, not measured increases in participant acceptance.

### Remaining validation

| Priority | Action | Required evidence |
|---|---|---|
| P1 | Verify selection after calibration. | Independent target trials, timeouts and unintended activations. |
| P1 | Repeat end-to-end messaging. | Correct composition, editing, insertion and explicit sending. |
| P1 | Verify revised tutorial and scrolling. | Actual four-direction movement, completion/skipping and cancellation. |
| P2 | Verify guidance and layout. | Stable, readable presentation during repeated tracking transitions. |
| P2 | Separate recovery and pause/resume checks. | Correct timing and controls staying paused until explicit resume. |
| P2 | Establish reuse boundaries. | Activity, service and process-restart results. |
| P2 | Verify telemetry delivery. | Received events tied to the distributed build and period. |

**Assessment:** Cycle 2 exposed a gap between successful setup and usable interaction. Subsequent development addressed the observed barriers, but detailed task times, clicking trials, retries and pointing measurements remain missing. The following alpha evaluation provides further user evidence rather than replacing these UAT outcomes.

# 6. Alpha & Beta Testing

Alpha examines first-use behaviour in a controlled setting; beta extends the evaluation to external users on their own devices without the team present. Serious alpha findings should be addressed and verified before the affected beta tasks are released.

## 6.1 Alpha Testing

### Plan — objectives and procedure

Alpha testing covered calibration/tutorial, selection, scrolling, AI-assisted messaging and tracking-interruption recovery.

The evaluation collected scenario outcomes, difficulty reports, comments and System Usability Scale (SUS) responses. The supplied records do not identify the exact session setting or confirm each participant's course affiliation; those details should accompany the archived alpha workbook.

### Participants and test conditions

| Participant | Date | Prior experience | Self-rated target-user match, 1–5 | Setup reported complete |
|---|---|---|---:|---|
| A1 | 2026-11-30 | None | 2 | Yes |
| A2 | 2026-11-30 | None | 2 | Yes |
| A3 | 2026-11-30 | None | 3 | Yes |
| A4 | 2026-12-01 | None | 2 | Yes |

A1–A4 correspond to `Tester1`–`Tester4` in the supplied workbook.

Device/OS, keyboard, external-app versions and APK/source commits were not recorded in the participant sheets. Completed setup does not establish independent installation or permission handling.

Target-user match ratings of 2–3/5 support a first-use usability interpretation, not a claim of effectiveness for people with motor impairments.

### Scenarios and completion criteria

| ID | Participant-sheet task | Completion criterion | Estimated time |
|---|---|---|---|
| S1 | Complete calibration and tutorial, including directional scrolling. | Reach tutorial completion. | 4–5 min |
| S2 | Open a map app, select search and Seoul National University, then view directions using gaze. | Complete the sequence without unintended selections. | 2–3 min |
| S3 | Navigate supported screens with vertical and horizontal scrolling. | Intended movement without unintended scrolling or hand input. | 2–3 min |
| S4 | Send a meeting-time message using predictions and a gratitude message using a prepared phrase. | Both intended messages sent explicitly, without hand input during the gaze task. | 9–10 min |
| S5 | Encounter tracking interruption and use recovery options. | Help appears and the user can choose troubleshooting or rest. | 3–4 min |

**Recording conventions and deviations**

- Outcomes are preserved as `Success — unaided`, `Success — with difficulty` and `Failed — gave up`.
- “With difficulty” does not specify whether assistance occurred; assistance levels are not reconstructed.
- Times above are estimates, not measured durations.
- Team Info describes a music-app S2, whereas participant sheets describe a map task. Results follow the participant sheets.
- Two participants failed S1 but recorded later outcomes. Skipping or assistance was not documented; later results remain included.
- S3 mixed content scrolling and launcher/system gestures. These require separate compatibility checks.

### Results — participant outcomes

| Participant | S1 Tutorial | S2 Clicking | S3 Scrolling | S4 Messaging | S5 Recovery |
|---|---|---|---|---|---|
| A1 | Failed — gave up | Success — with difficulty | Success — with difficulty | Failed — gave up | Success — unaided |
| A2 | Success — with difficulty | Success — with difficulty | Failed — gave up | Failed — gave up | Success — unaided |
| A3 | Failed — gave up | Success — with difficulty | Success — unaided | Failed — gave up | Success — unaided |
| A4 | Success — with difficulty | Failed — gave up | Success — unaided | Failed — gave up | Success — unaided |

| Scenario | Unaided | With difficulty | Gave up | Completion including difficulty |
|---|---:|---:|---:|---:|
| S1 Tutorial | 0/4 | 2/4 | 2/4 | 50% |
| S2 Clicking | 0/4 | 3/4 | 1/4 | 75% |
| S3 Scrolling | 2/4 | 1/4 | 1/4 | 75% |
| S4 Messaging | 0/4 | 0/4 | 4/4 | 0% |
| S5 Recovery | 4/4 | 0/4 | 0/4 | 100% |

Across 20 participant-scenario outcomes, **6 were unaided successes, 6 successes with difficulty and 8 abandoned failures**. Combined completion was 12/20, or 60%.

These are repeated outcomes from four participants, not 20 independent participants or a gaze-accuracy estimate.

**Main result:** recovery was completed unaided by all four participants, while none completed messaging. Every completed clicking task involved difficulty, and half the participants abandoned the tutorial.

### SUS results

SUS was calculated from ten 1–5 responses: odd items contribute `response − 1`, even items `5 − response`; the sum is multiplied by 2.5. Recorded totals match recalculation.

| Participant / statistic | SUS score |
|---|---:|
| A1 | 72.5 |
| A2 | 65.0 |
| A3 | 80.0 |
| A4 | 35.0 |
| **Mean** | **63.1** |
| **Median** | **68.8** |
| **Range** | **35.0–80.0** |

SUS is a usability score out of 100, not a success percentage. A3's score of 80 alongside an abandoned messaging task illustrates why subjective ratings must be read with task outcomes.

### Findings and implications

| Finding | Participant evidence | Follow-up |
|---|---|---|
| **Small targets blocked messaging.** | All four described difficulty with compact keys or holding gaze on the intended key. A3 specifically described a dense consonant layout. | Prioritize initial input and editing, then repeat both messages. Record correctness, corrections, time and assistance. |
| **Calibration completion did not guarantee stable control.** | A1 reported recentering after blinking or apparent recalibration; A4 reported movement despite holding still; A3 described selection failing after small gaze deviations. | Reproduce on known targets and compare raw, mapped and filtered observations. The participant's “recalibration” explanation is not an established cause. |
| **Tutorial completion and navigation were unreliable.** | A1 could not re-enter after Back. A3 reported selecting Skip while attempting downward scrolling. A2 was unsure whether scrolling or exit occurred. A4 requested clearer permission guidance. | Verify re-entry, separate action regions and use actual movement for completion feedback. |
| **Scrolling compatibility varied.** | A3 and A4 completed unaided; A4 found larger regions easier. A1 reported instability. A2 could move horizontally but not perform expected system/launcher gestures. | Separate content scrolls, horizontal pages and system-navigation actions. |
| **Spacing and editing needed checks.** | A1 reported a missing space after `안녕하세요` and requested larger keys/cursor movement. | Verify word completions, continuations and phrases separately, including caret position and gaze-operated correction. |
| **Resume instructions were unclear.** | All completed S5, but A2 asked whether reopening NoTouch was the only way to resume. | Test persistent pause, automatic help dismissal and notification resume separately. |
| **Guidance was needed after the tutorial.** | A4 was unsure whether control continued in other apps and whether poor control meant waiting or recalibrating. A1 struggled to read while fixating on a calibration point. | Explain calibration before collection and provide clear post-tutorial and state guidance. |
| **The concept was valued.** | Participants highlighted interaction across apps without extra equipment and potential value for users with limited hand use. | Continue development while measuring practical accessibility rather than inferring it from positive comments. |

### Changes reviewed and retest status

The original implementation review used **v76 / `8a1c8e8`**. Because alpha APK identities were not recorded, implementation presence alone cannot establish a verified post-alpha fix.

| Finding | Reviewed implementation | Status |
|---|---|---|
| Tutorial/scrolling mismatch | Service and v76 tutorial use four-direction edge bars without wink entry. | Reviewed; participant retest not supplied. |
| Down-scroll/tutorial conflict | Navigation-aware lower band and actual-movement tracking. | Original failure still requires reproduction and retest. |
| Home status movement | Fixed-height status-area change exists. | Readability retest pending. |
| Cursor shift after blinking | Filtering, freshness and post-blink handling exist. | Reported problem not marked resolved. |
| Candidate spacing | Word completion adds trailing space; continuation/phrase paths differ. | Reported example and other paths require retesting. |
| Resume discoverability | Notification includes `조작 재개`. | Availability implemented; independent discoverability unverified. |
| Compact keyboard targets | External keyboard with AI/phrase assistance remains in use. | No successful follow-up messaging result supplied. |
| Tutorial re-entry | User-facing re-entry requires explicit verification. | Open. |

**Later navigation follow-up — 2026-12-07:** commit [`378bba9`][navigation-commit] adds notification access, a launcher app-list action, separated top navigation/scroll regions and clearer pause/restart guidance. Automated and direct-action emulator checks passed, and Anna reported successful use on an S23 Ultra. Detailed per-case results and an independent alpha-participant retest were not supplied.

This follow-up addresses the direction of ALPHA-04 and ALPHA-07; it does not close all associated usability and compatibility questions.

### Unresolved issues and follow-up actions

| ID | Priority | Issue | Closure evidence |
|---|---|---|---|
| ALPHA-01 | P1 | Unstable gaze and inaccurate selection. | Known-target reproduction, linked change and repeated selection/timeout/unintended-action checks. |
| ALPHA-02 | P1 | All participants abandoned messaging. | Successful initial input, editing, insertion and explicit sending in the original two-message task. |
| ALPHA-03 | P1 | Tutorial completion/skipping/re-entry problems. | Complete all directions and verify exit, re-entry and completion on the distributed build. |
| ALPHA-04 | P2 | Content-scroll and system-navigation expectations mixed. | Separate supported cases and version-matched compatibility results. |
| ALPHA-05 | P2 | Candidate spacing and editing usability. | Reproduce the example and verify insertion types and correction flow. |
| ALPHA-06 | P2 | Permission and post-tutorial guidance insufficient. | First-time completion without live developer explanation. |
| ALPHA-07 | P2 | Pause/resume discoverability and timing unclear. | Separate persistent pause, automatic dismissal and explicit-resume results. |

These are triage identifiers, not links to already-created GitHub issues. No unintended sending, privacy incident or inability to stop control was established by the alpha records; the observed blockers are not labelled as proven P0 incidents.

The schedule and issue tracker should record owners, planned dates, implementation links and retest evidence.

### Telemetry lessons from alpha

| Evaluation need | Supporting technical data | Human/task record still needed |
|---|---|---|
| Successful selection | Gesture outcome and duration | Intended target, observed result and unwanted activations |
| Successful scrolling | Gesture/tracking events | Requested direction, actual movement and screen type |
| Messaging | Panel, insertion and prediction events | Final text, explicit send, corrections and assistance |
| Tracking stability | Availability, latency and frame errors | Known target and viewing conditions |
| Recovery | Tracking/error events | Prompt time, chosen path, recovery time and help |
| Reliability | Crash/ANR records | Receipt verification, build, reporting period and collection coverage |

Before relying on telemetry, confirm event receipt and build attribution, avoid double-counting callbacks, separate technical duration from task time, and treat missing data as unknown.

### Alpha assessment

Alpha supported the value of cross-application, equipment-free interaction and showed that the broad recovery task could be completed unaided. It also identified clear priorities: targeting accuracy, tutorial reliability and keyboard input.

The next evaluation should retain the failure conditions, use an identified APK and collect actual timing and assistance data. Implementation changes become verified usability improvements only after matching retests.

## 6.2 Beta Testing

### Plan status and relationship to alpha

The [Beta Testing Plan](Beta-Testing-Plan) extends alpha S1–S5 to independent use by external participants on their own phones.

The supplied plan identifies `main` at **`72d93c7`**, version **`0.16.4-calibration`**, versionCode **64**, as its planning baseline. Telemetry notes also refer to v65. Neither reference establishes the APK actually distributed to beta participants.

The original dates, participant targets and thresholds below are preserved as **proposed commitments**. Completed beta questionnaires were subsequently supplied; the results subsection below records the 13 December update separately from the original plan.

Alpha identified blocked tutorial/messaging tasks, mixed navigation expectations and unclear recovery guidance. Before beta distribution, the affected flows need verification, S2 must be standardized, and instructions must match the chosen release.

### Objectives and thresholds

| Objective | Measurement | Proposed success criterion |
|---|---|---|
| **O1 — Independent onboarding** | Installation/setup outcome, time, calibration retries and assistance. | ≥80% of external testers complete setup within 15 min without live assistance. |
| **O2 — Practical gaze control** | Predefined selection/scrolling trials and unintended actions. | ≥80% successful selection trials and ≥80% successful scrolling trials without touch assistance; average ≤1 unintended action per five-minute control block. |
| **O3 — Useful AI-assisted messaging** | Two scripted messages, time, quality and integration failures. | ≥80% complete both within 12 min without touch assistance after entering the conversation; predictions also meet the quality criteria below. |
| **O4 — Stability and recovery** | Started-session outcomes and recovery attempts. | ≥90% of started sessions reported crash-free; ≥80% of external testers recover within 3 min. |

Report percentages with raw counts. With five external testers, an 80% participant threshold requires four successes.

These are exploratory targets, not population-level reliability claims. Alpha results cannot be scored directly against them because task definitions, timing and assistance records differ.

### Participants and distribution

| Item | Plan |
|---|---|
| External recruitment | Target five out-of-class testers; minimum target three. |
| Recruitment channels | Personal contacts and university communities outside the course. |
| In-class group | Approximately three assigned testers, reported separately from external beta. |
| Device requirements | Front camera, Android 8.0/API 26+, and an ABI supported by the distributed APK. |
| Other prerequisites | Korean interface/task literacy and informed willingness to enable required permissions. |
| Device variety | Aim for at least two models and variation in Android version, screen size and glasses use. |
| Distribution | Invitation-based closed beta through a restricted APK link. |
| Materials | Installation/permission guide, task cards and feedback/bug form. |

Installation should not require Android Studio or ADB. Verify the distribution flow on a non-development phone before release.

If participants do not represent users with motor impairments, state that limitation. Independent use by general testers does not establish effectiveness for the intended accessibility population.

### Original proposed schedule

All dates are KST.

| Planned dates | Activity |
|---|---|
| 2026-11-30–12-06 | Recruitment, consent, APK/instruction checks and telemetry receipt verification |
| 2026-12-02–12-04 | Independent external sessions and assigned in-class testing |
| 2026-12-05–12-06 | Triage, necessary fixes and affected-scenario retests |
| 2026-12-07 | Analysis and remaining-limitations report |

These are planned dates, not evidence that activities occurred. Actual release/session dates must be entered from records. If the schedule changes, retain this version and add the revised dates with a reason.

### Procedure and scenarios

The original plan allocates approximately 40 minutes per participant, including setup and feedback. However, its five task budgets already total 40 minutes. A dry run must establish a realistic overall allocation and record any revision before the next execution.

Initial installation, permission dialogs and entering the designated conversation may use touch. Assistance during the gaze tasks is recorded separately.

| ID | Task | Outcome and measures | Planned budget |
|---|---|---|---|
| **B1 — Setup/tutorial**, extends S1 | Install, grant permissions, enable accessibility, complete nine-point calibration and its check, then the tutorial. | Completion without live assistance; time, retries, failed steps and help. | 15 min |
| **B2 — Dwell selection**, extends S2 | Five predefined selections on non-sensitive screens, including opening an app and selecting controls. Keep the sequence fixed for each device. | Intended activation, unintended actions, retries and touch assistance. | 5 min |
| **B3 — Four-direction scrolling**, extends S3 | Five trials: both vertical directions, both horizontal directions on a suitable multipage screen, and one repeated direction. | Actual movement, direction, unintended scrolling and compatibility. | 5 min |
| **B4 — AI-assisted messaging**, extends S4 | In a designated conversation, enter `약속 시간을 4`, complete a message meaning `약속 시간을 4시로 변경하자.`, then use the saved phrase `감사합니다`. Explicitly send each. | Both messages delivered; time, useful suggestions, corrections, editor failures and assistance. | 12 min |
| **B5 — Recovery**, extends S5 | Look away during active camera processing for approximately 20 s, then follow recovery/rest guidance. | Prompt behaviour, recovery/pause outcome, time and assistance. Touch recovery is permitted and recorded. | 3 min |

Recognition loss requires fresh camera observations and an eligible control state. A stalled camera pipeline is a separate condition.

Unsupported screens remain recorded as compatibility failures. Substitutions may be added without removing the original attempt. Any revised calibration or navigation procedure must identify the release to which it applies.

### Changes carried forward from alpha

| Alpha lesson | Beta procedure |
|---|---|
| Unknown APK/device context limited diagnosis. | Record commit, versionCode/versionName, APK hash, device/OS, launcher, keyboard and external-app versions. |
| S2 differed between sheets. | Freeze one task definition and matching instructions before execution. |
| Failed prerequisites obscured later outcomes. | State how to continue after failure and distinguish failed, blocked, assisted and abandoned attempts. |
| Actual task times were missing. | Record start/end times, retries, corrections and touch interventions. |
| Content scrolling and system gestures were mixed. | Test them separately and declare supported configurations. |
| Messaging exposed keyboard and spacing problems. | Verify initial input and each insertion path; use only synthetic messages. |
| Recovery success hid uncertainty about resume. | Test automatic return, persistent pause and explicit resume as separate actions. |

### Telemetry and instrumentation

The supplied plan describes Firebase Analytics, Crashlytics/NDK and a recent-event export. Implementation does not establish successful event delivery or automatic measurement of user intent.

| Measure | Definition / source | Important boundary |
|---|---|---|
| Participation and setup | Recruitment IDs and B1 records | Process sessions are not unique people; installation failures remain visible. |
| Calibration application | Applied `calibration_apply` events / all application events; also report starts never reaching application | Calibration acceptance is not pointing accuracy. |
| Task completion/time | Independent successful attempts / initiated attempts, by scenario; task start to completion or abandonment | Participant form/timer required. |
| Gesture outcomes | Completed, rejected, blocked and cancelled dispatch outcomes | Technical completion is not intended task success; avoid counting intermediate requests twice. |
| Tracking | Missing/stale delivered frames and per-window processing/delivery latency | Do not confuse the missing-frame fraction with valid availability or pool different phases silently. |
| Feature usage | `feature_usage` counts grouped by feature | Requests are not successful tasks. |
| Technical response time | Gesture callbacks, insertion outcomes and AI/config HTTP requests | Excludes portions of dwell, queueing and rendering; not end-to-end task latency. |
| Crash/stability | Crashlytics plus participant-reported session outcomes | Missing reports do not prove crash-free operation. |
| Recovery | Participants completing B5 within 3 min / participants attempting B5 | Assisted and independent outcomes reported separately. |
| AI usefulness | Fixed-prompt ratings and request-to-visible-result timing | HTTP telemetry does not replace human quality review. |

**ANR target:** the supplied Beta plan specifies **<1%** of distinct eligible collected Firebase sessions containing an ANR, restricted to Android 11+, for one build and reporting period. Older versions are unsupported for this measure; no eligible records means insufficient evidence.

The alpha documentation also refers to an ANR process-session measure. These definitions must be reconciled against the actual query before reporting. Neither should be equated with Google Play's user-based ANR metric.

Implementation references: [telemetry documentation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/f38f60a/docs/telemetry.md) and [prepared ANR SQL](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/f38f60a/docs/telemetry-anr-rate.sql).

**Verification still required**

- Confirm the distributed APK contains the intended Firebase configuration. `app/google-services.json` is ignored by Git; a successful build alone does not establish uploads.
- Confirm normal events in DebugView and verify build/session attribution.
- On a disposable test build/device, confirm receipt of a deliberate fatal crash and real OS ANR; exclude induced failures from release KPIs.
- Verify persisted opt-out behaviour and export delivery.
- Check the ANR query's exact denominator and reporting period before running it.

The plan reports BigQuery linkage in Seoul with streaming disabled, but export contents and live aggregation were not verified. Cloud setup remained blocked, and no scheduled aggregation or measured ANR percentage was supplied.

The local recent-event export retains only the latest **300 events in memory**. It is a diagnostic snapshot, not a complete session archive.

### Consent and privacy

The planning baseline enables telemetry by default unless a prior opt-out is saved. Participants must therefore receive collection information before first launch, including the disable setting. A telemetry-free build should be available when needed.

Gaze processing runs on-device. The plan states that custom telemetry avoids camera images, audio, message text, app labels/package names, landmark features and API keys, while including estimated gaze coordinates, timing and standard device/app metadata. Crash reports additionally include exception/stack and session information; these require privacy review.

Online prediction processes the current draft through the relay/provider when its panel is active. Explain this before B4 and use synthetic text in a designated conversation. Historical consent-dialog descriptions do not establish a current in-app opt-in.

Keep contact information separate from participant IDs. The plan specifies deletion of team-held raw forms and diagnostic exports within **30 days after the final report**; aggregate findings may remain. Verify Firebase retention separately. Disabling collection does not delete earlier uploads.

### App-specific AI evaluation

**Gaze control:** B2–B3 use predefined intended actions. An additional five-target check after calibration records successful selections, timeouts, unintended selections and missing tracking. Estimated coordinates and click locations are not ground truth. Calibration-fit or same-fixation holdout error is diagnostic, not independent gaze accuracy.

The Iteration 3 frozen gaze evaluation is already documented in Section 3. The Beta plan's statement that no separate AI evaluation was identified does not apply to this consolidated page.

**Online prediction:** the supplied plan proposes ten fixed synthetic Korean prompts, each requested three times, covering schedule changes, gratitude, short replies, incomplete words and ambiguous fragments. Two team members rate outputs independently and retain original scores before resolving disagreements.

| Dimension | Rubric |
|---|---|
| Intent preservation | 0: contradicts the prompt; 1: partly relevant/substantial editing needed; 2: preserves meaning. |
| Korean fluency | 0: unusable; 1: understandable but awkward; 2: natural and usable. |
| Unwarranted additions | Pass/fail: no unsupported recipient, place, time or commitment. |
| Technical validity | Pass/fail: displayable/selectable for the current draft without applying obsolete content. |

A response is useful when at least one suggestion scores 2 for both intent and fluency and passes the unsupported-additions check.

| Proposed measure | Threshold |
|---|---|
| Useful suggestions | ≥80% of valid reviewed responses |
| Valid response availability | ≥95% of scripted requests |
| Visible-result latency | Median ≤5 s; p95 ≤15 s on the recorded network |
| Stale suggestion application | Zero |
| Draft-loss failures | Zero |
| Sending caused solely by prediction arrival/selection | Zero |

Offline, timeout and rapid-draft-change cases must preserve the draft and allow direct input.

**Evaluation-set requirement:** ten prompts repeated three times produce 30 requests, not automatically 30 separately specified test cases. Before treating this as the formal text-prediction AI evaluation, commit at least 30 defined cases with inputs, expected behaviour/rubrics and thresholds. Preserve the original ten prompts, document additions, and record the provider/model version, prompt version, decoding settings and exact execution command. No completed text-prediction quality results are claimed here.

### Feedback and bug handling

Use a feedback form covering setup clarity, control, unintended actions, prediction usefulness, fatigue and willingness to use NoTouch again. Optional ten-minute interviews may clarify recurring problems.

Bug reports should include build, device/OS, scenario, expected/actual behaviour, approximate time and reproduction steps. Screenshots and diagnostic exports are optional and should exclude private content.

| Priority | Examples | Response |
|---|---|---|
| P0 — Critical | Unintended sending, private-data exposure or inability to stop control | Suspend distribution or the affected task; verify before resuming. |
| P1 — High | Reproducible crash, blocked setup, unusable core control or draft loss | Triage within 24 h; prioritize before further affected testing. |
| P2 — Medium | Recoverable selection errors, intermittent prediction failure or unclear guidance | Assign owner, fix plan and workaround. |
| P3 — Low | Cosmetic or minor wording defects | Track for a later release. |

Create linked issues for actionable defects and duplicates. Close an issue only after reproducing the original failure, verifying the change and repeating the affected scenario on the reporting or comparable device. Changes to shared gaze/editor behaviour require related regression checks.

### Results — completed beta questionnaires (13 December 2026 update)

**Sources:** “Beta Testing - NoTouch (1) (1).xlsx”, five Tester worksheets, cells C9:C28; “Team 17 - Beta Testing Plan (from Wiki).pdf”, objectives on pages 1–2, scenarios on pages 4–5, and AI criteria on pages 9–10. The original [Beta Testing Plan](Beta-Testing-Plan) remains unchanged. The [Release Readiness Report](Release-Readiness-Report) contains the corresponding release assessment.

The team reports five participants (one external and four in-class), tested during **7–11 December 2026**. These dates and group totals are team-provided metadata, not fields in the workbook. The mapping from individual responses to participant group is not supplied, so the pooled results below are descriptive and do not establish external-group acceptance. The planned external recruitment minimum of three was not reached. Device/model coverage and the actual tested APK commit/hash remain unverified.

#### Participant outcomes

| Participant | Selection successes / 5 | Scroll successes / 5 | Unintended clicks / scrolls | Successful / attempted messages | AI usefulness / 5 | Calibration retries |
|---|---:|---:|---:|---:|---:|---|
| 01 | 2 | 3 | 8 / 4 | 1 / 2 | 5 | 3 |
| 02 | 1 | 1 | 11 / 6 | 1 / 2 | 4 | 3 |
| 03 | 1 | 4 | 5 / 1 | 1 / 4 | 2 | About 5 |
| 04 | 2 | 3 | 8 / 3 | 1 / 3 | 3 | 5 |
| 05 | 1 | 0 | 0 / 0 | 0 / 3 | 2 | 20 or more |
| **Total / mean** | **7/25 (28%)** | **11/25 (44%)** | **32 / 14 total; 6.4 / 2.8 mean** | **4/14 (28.6%)** | **3.2/5 mean** | No exact mean: two entries are approximate/open-ended |

Participant 05 reported a cursor stuck in a corner. Their zero unintended actions therefore do not demonstrate successful or stable control. Glasses use is team-confirmed; there is no matched comparison establishing glasses as the cause.

All five reported installation/setup completion, taking under one minute, two minutes, about two–three minutes, three minutes, and about five minutes respectively. Participant 05 qualified setup as poorly functioning. These answers do not establish completion of the full calibration/tutorial endpoint: Participant 01 reported being unable to advance the tutorial.

All five reported recovery or pause, approximately one minute for Participants 01–04 and immediately for Participant 05. These are estimated self-reports, not instrumented timing or proof of every recovery path. B5 permits touch recovery when gaze is unavailable.

#### Assessment against the original plan

| Objective | Original criterion | Observed result and judgment |
|---|---|---|
| O1 — Independent onboarding | At least 80% of external testers complete full B1 within 15 minutes without live assistance. | **Insufficient evidence.** Installation/setup answers do not establish tutorial completion, independence, or external-group performance. |
| O2 — Gaze selection and scrolling | At least 80% of trials succeed without touch assistance for each feature; no more than one unintended action per five-minute block on average. | **Not met in the pooled sample:** 28% selection, 44% scrolling, with mean unintended counts 6.4 and 2.8. Trial-level assistance was not recorded consistently; these are not unassisted success rates. |
| O3 — AI-assisted messaging | At least 80% of external testers complete both scripted messages within 12 minutes without touch after entering the conversation. | **Not met among recorded respondents:** 0/5 reported two successful messages. The supplementary 4/14 attempt rate is not the original participant-level endpoint. Script adherence and independent delivery are unverified. |
| O4 — Recovery and stability | At least 80% of external testers recover within three minutes and at least 90% of started sessions are reported crash-free. | Recovery was reported within the limit by 5/5 in the pooled sample; external-only and assisted/independent results cannot be separated. **Overall O4 remains insufficiently evidenced:** all started sessions and explicit crash-free outcomes are unavailable. |

#### Experience ratings and qualitative findings

Mean ratings were setup clarity **3.8/5**, ease of selection **2.4/5**, ease of scrolling **2.8/5**, prediction usefulness **3.2/5**, fatigue **3.6/5**, and willingness to use again **3.2/5**. Higher fatigue means more burden; these descriptive ratings have no original pass/fail threshold.

Feedback identified jitter during fixation, small screen/keyboard targets, posture sensitivity, unclear calibration progress/retry reasons, and a blocked tutorial. Participants 02 and 04 explicitly reported touch assistance. Participant 04 perceived improvement over alpha, but this is qualitative feedback rather than a matched before/after accuracy result. Two missing or brief assistance answers do not establish independent completion.

#### AI quality, telemetry and limitations

The usefulness rating is not the planned 80% useful-response criterion. No completed dataset for ten synthetic Korean prompts, three requests each and two independent raters is supplied. Therefore controlled usefulness, >=95% valid responses, median visible-result latency <=5 seconds/p95 <=15 seconds, and zero stale application/draft loss/prediction-triggered sends remain unverified. Workflow success combines gaze selection, editor usability and prediction quality; it is not standalone language-model accuracy.

No build-matched usage, response-time, crash or eligible Firebase-session ANR export accompanies these questionnaires. The original <1% ANR KPI cannot be inferred from missing reports; the later ANR-termination relay is a different measure. See Release Readiness Sections 2.2–3 for definitions and evidence limits.

The original plan proposed independent sessions on 2–4 December, fixes/retesting on 5–6 December, and analysis on 7 December. The team-reported 7–11 December period and one-external/four-in-class composition are deviations, not changes to the original thresholds. The workbook contains aggregate self-reports, not complete timed trial logs. Keep failed, abandoned and potentially assisted attempts in the totals. Do not combine this sample with the four alpha participants, the early gaze baseline, or single-user feature pilots.

**Beta assessment:** selection and scrolling remain below the original targets, and no respondent reported the required two-message completion. Full independent onboarding, crash-free operation, controlled AI quality and external-group acceptance are not established. These results support further supervised testing rather than a claim of readiness for independent public use.



[eval-report]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/README.md
[eval-protocol]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/086e87a63e632e3136e4dd1ed94b929bd2300bdc/docs/evaluation/iteration3/protocol.json
[pre-run]: https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/086e87a63e632e3136e4dd1ed94b929bd2300bdc
[raw-data]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/raw/ANNA
[selection]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/analysis-inputs.json
[frozen]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/raw-inputs.sha256
[derived]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/data/derived
[figures]: https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/figures
[navigation-report]: https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9b5278c0d042cde96dd8f7791c855aa449/docs/testing/navigation-recovery/README.md
[navigation-commit]: https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/378bba9b5278c0d042cde96dd8f7791c855aa449