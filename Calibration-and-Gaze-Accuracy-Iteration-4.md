# Calibration and Gaze Accuracy — Iteration 4

Owner: Kim Gyulim | Updated: 2026-11-20

## Scope and implementation reference

This contribution covers personal calibration, gaze stability and diagnosis of inaccurate predictions. Text-entry has been reassigned and is outside this contribution.

- Branch: [`gaze-tracking-improvements`](https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/gaze-tracking-improvements)
- Implementation reference: [`0b65352`](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/0b65352), APK v29.
- [Download the v29 test APK](https://drive.google.com/file/d/1GTfUeOlvOmeWxU4NBA6mwk80Vl0pI5Nm/view)

**Status:** implemented with automated verification; physical-device accuracy validation of v29 is pending. This is a branch-specific contribution, not a claim that the team baseline or main already includes these changes. The team's existing nine-point calibration documentation and UAT records refer to a different implementation and must not be combined with v29 results without identifying the tested build.

## 1. Implemented behavior and dependencies

CameraX captures front-camera frames. MediaPipe detects face, eye and iris landmarks, providing regions and tracking information. The pretrained iTracker model uses face/eye crops and a face grid to produce a raw two-dimensional gaze estimate. A personal affine regression maps that estimate to normalized screen coordinates. Stabilization then produces the displayed pointer, with input-validity checks before interaction.

The Android implementation uses CameraX, MediaPipe Tasks Vision and OpenCV DNN to execute the bundled Caffe iTracker model locally. This core pipeline does not require an LLM API or network connection. Calibration fits the small coordinate mapping; it does not retrain iTracker or MediaPipe. Head-pose information is available for diagnostics, but arbitrary head movement and distance changes are not established as compensated successfully.

The current flow retains the pre-calibration face/iris measurement step, followed by five calibration targets. The pretrained model weights remain fixed. An accepted mapping is held in the current tracking session; persistence across a stopped/restarted service is not promised by this version.

## 2. Iteration 4 changes and intended effects

| Change | Reason and expected effect | Evidence limit |
|---|---|---|
| Stabilization from v28: median/time-based smoothing and spike confirmation | Reduce visible jitter and isolated coordinate jumps; uncertain input should not immediately trigger actions. | Filtering cannot correct systematic gaze-estimation errors. No measured human accuracy gain is claimed. |
| Fit multiple observations per calibration target | The previous implementation reduced each fixation to one median anchor, concealing within-fixation noise. Keeping samples exposes unstable estimates. | Noisy model output can still prevent usable calibration. |
| Separate later samples for temporal validation | Avoid accepting a mapping based only on the points used to fit it. | These are later samples at the same targets, not unseen spatial targets or independent users. |
| Check mapped jitter and validation error before activation | Reject a fit that amplifies raw fluctuations or fails to map held-out samples consistently. | Thresholds are engineering gates, not demonstrated usability guarantees. |
| Explicit calibration failure report | Explain rejection and distinguish whether a previous session mapping remains available. | Device-level UI and recovery verification is still required. |
| Raw/mapped/filtered diagnostics | Determine whether instability starts in iTracker output, is amplified by calibration, or appears later. | Actual S23 recordings are still needed to establish the user's root cause. |

No additional smoothing filter was introduced or tuned in v29.

### Calibration fitting and acceptance logic

For the normal five-target collection, the audit retains the last 22 valid samples at each target. The first 14 samples per target fit the affine mapping; the remaining eight validate it. Targets contribute equal numbers of observations. Ridge regularization scales with training-row count (`0.006 × n`). The audit helper also supports groups with 20–21 samples, with correspondingly fewer validation samples; it rejects groups below 20.

All three quality conditions must hold:

| Metric | Current acceptance limit |
|---|---|
| Largest within-target mapped RMS jitter | ≤ 0.08 |
| Temporal-holdout RMS target error | ≤ 0.12 |
| Temporal-holdout P90 target error | ≤ 0.20 |

Metrics use normalized screen coordinates, not degrees of visual angle or measured millimetres on the display. A rejected candidate does not replace the previous in-memory mapping. If no prior mapping exists, rejection must not be described as successful calibration.

## 3. Usage and diagnostic procedure

1. Place the phone steadily in portrait orientation, enable the required camera/overlay/accessibility permissions and start tracking.
2. Complete the face/iris measurement and follow the five calibration targets with open eyes. Record any prompts, retries or failure messages.
3. If calibration fails, read the quality report and retry under stable viewing conditions. Completing collection alone is not proof of accurate pointing.
4. For unstable pointing, open **Home → settings/developer → 시선 원인 진단 · 6초 고정 응시**. Look at the stationary centre target: one second is used for settling and five seconds for measurement. The pointer and actions are suppressed during the measurement.
5. Use **진단 결과 공유** to share the numeric report when needed. The diagnostic can also run without an accepted mapping to inspect raw iTracker output alone. It does not automatically change calibration.

The app stores `last-calibration-audit.json` and `last-gaze-diagnostic.json` in app-private storage. Reports separate raw gaze, unclipped mapped coordinates and filtered coordinates, with timing and available head-pose information. They do not contain camera images or upload automatically.

## 4. Acceptance criteria and UAT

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

## 5. Automated verification

Recorded v29 verification: **126 JVM tests, zero failures/errors**, debug APK build and Android lint completed successfully. These are whole-application suite results, not 126 new calibration tests. Existing results were inspected for this documentation update; tests were not rerun solely to edit the wiki.

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug -PtargetAbi=arm64-v8a --offline --no-daemon --console=plain
```

Relevant evidence includes `CalibrationAuditTest.kt`, the app's other calibration/model tests, Gradle JUnit XML results and `build-audit-v29-final.log`. The CPU model smoke test checks loading and expected fixture behavior, not gaze accuracy on people. Synthetic tests exercise fitting and rejection logic; they cannot establish physical-device usability.

Implementation details and evidence limits are recorded in [`docs/calibration-audit-v29.md`](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/0b65352/docs/calibration-audit-v29.md).

## 6. Known limitations and next steps

- Raw iTracker noise versus calibration amplification has not yet been isolated on the affected S23. Collect numeric reports before modifying input geometry or adding more filters.
- MediaPipe-derived crop geometry differs from the original model's training detector; this remains an unvalidated source of domain mismatch.
- Temporal validation at calibration targets does not establish accuracy elsewhere, robustness across head movement, or performance for different users.
- Rejected calibration may require retries; stricter quality gates do not themselves make the underlying model more accurate.
- Full head-motion/distance compensation, small-button accuracy and cross-session mapping reuse are not verified capabilities of this branch.
- Next: obtain fixed-target raw/mapped traces, identify the earliest unstable stage, address that cause, and repeat an independent target evaluation with exact APK/commit and viewing conditions recorded.
