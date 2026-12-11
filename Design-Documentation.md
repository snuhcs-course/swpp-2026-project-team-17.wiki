# Design Documentation
# Project: NoTouch

## Table of Contents

* [1. Document Revision History](Design-Documentation#1-document-revision-history)
* [2. Branch Description](Design-Documentation#2-branch-description)
* [3. System Design](Design-Documentation#3-system-design)
* [3.1 System Architecture](Design-Documentation#31-system-architecture)
* [3.1.1 High-level Architecture](Design-Documentation#311-high-level-architecture)
* [3.1.2 Technology Stack & Libraries](Design-Documentation#312-technology-stack--libraries)
* [3.2 Design Details](Design-Documentation#32-design-details)
* [3.2.1 Gaze-dwell Algorithm](Design-Documentation#321-gaze-dwell-algorithm)
* [3.2.2 Scrolling](Design-Documentation#322-scrolling)
* [3.2.3 Enlarge Feature](Design-Documentation#323-enlarge-feature)
* [3.2.4 Retargeting](Design-Documentation#324-retargeting)
* [3.2.5 Recovering from Error](Design-Documentation#325-recovering-from-error)
* [3.2.6 Texting](Design-Documentation#326-texting)
* [3.2.7 Calibration and Gaze Accuracy — Iteration 4](Design-Documentation#327-calibration-and-gaze-accuracy--iteration-4)
* [3.2.8 Calibration and Gaze Processing — Iteration 5](Design-Documentation#328-calibration-and-gaze-processing--iteration-5)
* [3.2.9 Telemetry and Reliability Instrumentation](Design-Documentation#329-telemetry-and-reliability-instrumentation)
* [3.2.10 Decisions and Follow-up from Testing](Design-Documentation#3210-decisions-and-follow-up-from-testing)
* [3.3 Design Patterns](Design-Documentation#33-design-patterns)

# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| Rev.1.0 | 2026.10.09 | Initial Version; Related research on calibration pipeline design |
| Rev.2.0 | 2026.10.23 | Branch descriptions, high-level architecture, pipeline, tech-stack added |
| Rev.3.0 | 2026.11.20 | Added retargeting design and algorithm analysis, including target sampling, global bias correction and application limits; improved formatting of the Enlarge and retargeting sections. |
| Rev.3.1 | 2026.11.20 | Documented Gyulim's five-target iTracker calibration, quality gates and raw/mapped diagnostics, with branch and evidence limits. |
| Rev.5.0 | 2026.12.04 | Updated the design against v76 / 8a1c8e8; documented integrated edge-bar scrolling, native-editor text assistance, current calibration, recovery timing, telemetry and testing-informed follow-up; retained historical feature and branch designs with explicit scope. |
| Rev.5.1 | 2026.12.11 | Added Kim Gyulim’s final calibration/shared-selection update under Section 3.2.8, including integrated fixes, coordinate contracts and verification limits; other contributors’ sections retained. |

# 2. Branch Description

## Iteration 5 Integration Reference

The reviewed application is APK **v76**, version **0.17.6-bar-tutorial**, at source commit [`8a1c8e8`](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/8a1c8e8).

The application tree now integrates camera-based gaze processing, calibration, clicking, edge-bar scrolling, the tutorial, recovery guidance and native-editor text assistance. The earlier statement that no feature branches had been merged is no longer the current integration status.

| Area | Reviewed v76 state |
|---|---|
| Gaze estimation | CameraX and MediaPipe landmark-based processing with personal screen mapping and stabilization. |
| Calibration | Nine targets, result review, single-target retry, full restart and explicit model application. |
| Clicking | One-second dwell interaction with cancellation and repeated-selection prevention. |
| Scrolling | Four-direction edge bars used by the tracking service and tutorial. |
| Tutorial | Calibration completion, dwell-click practice, four-direction scroll practice and completion screen. |
| Recovery | Recognition-loss help, recovery screen, pause/resume and notification controls. |
| Text assistance | External editor/keyboard integration, AI candidates and frequently used phrases. |
| Telemetry | Firebase Analytics, Crashlytics/NDK and a separate ANR session-upload path. |
| Enlarge/Easy Control | Historical design retained below; its earlier launcher/card workflow is not established as integrated in the reviewed application. |
| Five-target retargeting | Historical experimental design retained below; the separate procedure is not the reviewed v76 calibration flow. |
| iTracker/OpenCV gaze inference | Historical experiment; not the active v76 gaze-processing path. |

Implementation presence does not establish successful device-level acceptance or usability. The supplied UAT and alpha records do not identify their installed source commits sufficiently to equate them with this reference.

## Historical Branch Descriptions

The following table preserves the earlier branch descriptions. It records development history rather than the current integration state of every branch.

| Branch | Main Contents | Clicking | Scrolling | App Tutorial | Retargeting | Text-Entry |
|---|---|:---:|:---:|:---:|:---:|:---:|
| `main` | Initial baseline UI, camera setup, and calibration | ❌ | ❌ | ❌ | | |
| `feature/home-screen` | Refined home screen based on the Figma design; app tutorial; baseline camera setup and calibration | ❌ | ❌ | ✅ | | |
| `feature/gaze-dwell-click` | Refined home screen, baseline camera setup and calibration, and gaze dwell-click | ✅ | ❌ | ❌ | | |
| `home-gaze-integration` | Integrate the whole end-to-end pipeline, add more features including advanced scrolling, re-calibratration | ✅ | ✅ | ✅ | | |
| `gazecapture-experiment` | An experimental gaze-estimation branch integrating the pretrained GazeCapture iTracker model into the existing home screen, nine-point calibration, and tutorial flow. | only in tutorial | ❌ | ✅ | | |
| `feature/retargeting` | After calibration is completed, and before heading towards tutorial, users complete retargeting and gaze correction is added from there. | ✅ | ✅ | ✅ | ✅ | ❌ |
| `evaluation/clicking` | Evaluate clicking accuracy through time, location, and button sizes | ✅ | ✅ | ✅ | ❌ | ❌ |
| 'feature/recovering-from-error' | Help user recover from eye-tracking error state. | ✅ | ✅ | ✅ | ❌ | ❌ |
| 'feature/texting' | Users can compose messages through gaze or touch using preset phrases, Korean typing, and optional AI suggestions. | ✅ | ✅ | ✅ | ✅ | ✅ |

# 3. System Design

## 3.1 System Architecture

### 3.1.1 High-level Architecture

<img width="520" height="240" alt="image" src="https://github.com/user-attachments/assets/eec10309-e82c-4b76-b272-9ac56311152a" />

The image above is retained as the earlier architecture reference. The following diagram describes the reviewed Iteration 5 application and its external services.

```mermaid
flowchart TD
    Camera["Front-facing camera"] --> CameraX["CameraX frame analysis"]
    CameraX --> MediaPipe["MediaPipe face and iris landmarks"]
    MediaPipe --> Features["Eye observations and features"]
    Features --> Calibration["Personal nine-target screen mapping"]
    Calibration --> Pipeline["Gaze filtering and input-validity checks"]
    Pipeline --> State["TrackerState"]
    State --> Overlay["Gaze cursor and edge-bar feedback"]
    State --> Interaction["Dwell and edge-scroll interaction"]
    Interaction --> Accessibility["ControlAccessibilityService"]
    Accessibility --> Apps["External applications"]

    State --> Recovery["Recognition-loss help and recovery"]
    State --> Tutorial["Calibration and interaction tutorial"]

    Accessibility --> Writing["WritingController and NativeWritingPanel"]
    Writing --> Editor["Bound external editor and native keyboard"]
    Writing --> Predictions["WritingPredictions"]
    Predictions --> Relay["HTTPS prediction relay"]
    Relay --> Provider["AI provider"]

    State --> Telemetry["NoTouchTelemetry"]
    Interaction --> Telemetry
    Writing --> Telemetry
    Telemetry --> Analytics["Firebase Analytics"]
    Telemetry --> Crashlytics["Firebase Crashlytics and NDK"]

    Exits["Android process-exit history"] --> ANR["ANR session ledger and uploader"]
    ANR --> Endpoint["Authenticated telemetry endpoint"]
    Endpoint --> Redis["Redis session aggregation"]
    Redis --> Dashboard["Private telemetry dashboard"]
```

Camera-based gaze estimation and personal calibration run on the device. Online prediction and telemetry are separate network paths.

The prediction relay receives editor text for prediction. Custom telemetry records technical usage and tracking information. The separate ANR endpoint receives session/build/timestamp and ANR-termination information; it does not receive editor text or camera frames.

### 3.1.2 Technology Stack & Libraries

* **Platform:** Android
* **UI:** Native Android Views built with Kotlin
* **Camera:** CameraX
* **Face and eye landmarks:** MediaPipe Tasks Vision
* **Minimum Android version:** Android 8.0 / API 26
* **Compile/target SDK:** 35
* **Cross-application interaction:** Android AccessibilityService and accessibility overlays
* **Camera lifecycle:** Camera foreground service with an ongoing notification
* **Usage analytics:** Firebase Analytics
* **Crash reporting:** Firebase Crashlytics and Crashlytics NDK
* **ANR termination detection:** Android 11+ ApplicationExitInfo
* **Prediction relay and telemetry API:** Node.js serverless handlers under `server/vercel`
* **Shared ANR aggregation:** Redis
* **Client tests:** JUnit-based JVM tests, with separate device/instrumentation coverage where available
* **Server tests:** Node.js tests

Firebase plugins are conditionally applied when `app/google-services.json` exists. A successful APK build without that configuration does not establish Firebase upload capability.

## 3.2 Design Details

### 3.2.1 Gaze-dwell Algorithm

<img width="100%" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/193a2a4d-07e9-4955-bf2a-be18a452f645" />

**Iteration 5 implementation details**

`GazePipeline` supplies validated gaze observations to `InteractionEngine`. Dwell progress is associated with the current target rather than accumulated across unrelated selections.

Where an accessible target identity is available, it is used to preserve the identity of the intended control. Otherwise, spatial proximity provides the fallback fixation check.

The interaction engine:

1. Rejects stale, out-of-order or invalid observations for interaction.
2. Checks whether an edge-scroll bar owns the input.
3. Cancels pending dwell when gaze is invalid, the eyes are not open or the target changes.
4. Activates a target after the required one-second dwell.
5. Remembers the selected target to prevent repeated activation during continued fixation.
6. Requires the user to leave the selected target before another selection is armed.

The reviewed tracking service uses a 500 ms freshness bound for interaction input. Dwell timing uses result receipt timing so queued observations do not substitute for real-time fixation.

Global actions are additionally gated by tracking, control, calibration, recovery, fault and writing-input state. A visible pointer alone is not sufficient authorization to dispatch an action.

Technical gesture completion means that Android completed the dispatch callback. It does not prove that the intended external control changed state.

### 3.2.2 Scrolling

The reviewed v76 tracking service and tutorial use four-direction edge bars. The earlier wink-toggle and outer-third workflow is superseded for these application paths.

**Bar placement**

- The upper bar accepts gaze near the top screen edge, excluding the corners.
- The left and right bars accept gaze near their respective edges, excluding the corners.
- The lower bar is positioned above the system navigation area.
- Corners do not compete between two directions.

The lower gaze band is calculated from display height, density and navigation inset. Its nominal height is 48 dp, with an 8 dp gap above the navigation area.

**Activation and repetition**

`EdgeScrollBar` tracks a candidate direction and continuous valid gaze:

1. Entering a bar starts its activation interval.
2. After 300 ms, the direction becomes active for feedback.
3. Progress advances over the following 500 ms.
4. The first scroll can be issued after 800 ms of sustained gaze.
5. Repeated gestures are separated by at least 1.1 seconds.

Looking away from the bars stops new bar-triggered gestures. Invalid, closed-eye, missing or stale input resets pending bar progress.

While a bar owns input, ordinary dwell clicking is suppressed so the same gaze does not also select content.

**Tutorial consistency**

The tutorial uses `ScrollController(useBars = true)`, matching the tracking service. It measures actual movement of its practice content in all four directions and updates completion badges.

Its instructions state that looking at a bar moves the content and looking at the centre stops it. A wink is not required.

**Compatibility boundary**

Content scrolling and system navigation gestures are different operations. Opening a notification shade, navigating launcher pages and moving a third-party content list require separate device-level checks.

Alpha reports of failed edge-origin drags must not be interpreted as proof that every content-scroll direction failed, or dismissed as user misunderstanding without reproduction.

### 3.2.3 Enlarge Feature

**Historical scope:** this subsection preserves the earlier Enlarge/Easy Control design. Its settings, launcher and candidate-card workflow are not established as integrated in the reviewed v76 application. References to wink scrolling below describe that historical feature context.

#### Enabling and disabling

Users can enable or disable the feature:

- During the tutorial, after scroll practice.
- Through **Home → Easy Control · Settings**.
- By selecting **Normal Control (일반 조작)** in the assistance panel to turn it off.

The preference is saved across app restarts. The default is **OFF**.

Turning the feature off removes the assistance interface. Normal gaze tracking, dwell clicking, wink scrolling, and dictation remain available.

#### Assistance workflow

1. The app observes recent calibrated gaze positions and dwell progress.
2. Repeated unsuccessful selection attempts within a small area can trigger assistance.
3. Visible, accessible buttons and input fields near that area are ranked by their distance from the recent gaze positions.
4. Up to **three candidates** appear as large cards.
5. The user selects a card by looking at it for **one second** or by touching it.
6. The panel closes and activates the original control in the source app.

Automatic assistance requires at least **two nearby candidates**. Users can also open the panel manually through the **Easy Control launcher**.

### 3.2.4 Retargeting

**Historical scope:** the separate five-target bias-correction procedure below describes the earlier retargeting implementation. It is not the reviewed v76 nine-target calibration/review procedure. No current integration or measured accuracy gain is inferred from retaining this design.

Retargeting applies a small screen-coordinate correction after the initial gaze model predicts a gaze position. The implementation on retargeting measures a user’s cursor bias at several screen locations, then uses the average bias to shift subsequent predictions.

This is a **global translation correction**: it adjusts the same horizontal and vertical offsets everywhere on screen.

#### Target sequence and measurement

After initial calibration, the app presents five targets in this order:

| Order | Target | Position |
|---|---|---|
| 1 | Top-left | (20%, 20%) |
| 2 | Top-right | (80%, 20%) |
| 3 | Bottom-right | (80%, 80%) |
| 4 | Bottom-left | (20%, 80%) |
| 5 | Center | (50%, 50%) |

For each target, it waits **900 ms** for the user’s gaze to settle, then collects valid tracking samples. A point is measured after **at least 2 seconds and 12 samples**. If that threshold is not reached, the app advances after **8 seconds**; the point is recorded as invalid if it still has fewer than 12 samples.

For each valid point, the app calculates the **median predicted gaze position** and its **median absolute deviation (MAD)**, which indicates how much the samples varied while the user fixated on the target.

#### Bias estimation

Target and predicted positions are normalized to the display dimensions. The signed bias is averaged across all valid points:

```text
biasX = average(predictedX − targetX)
biasY = average(predictedY − targetY)
```

#### Correction and application

The correction reverses that bias and limits each axis to at most **8% of the screen**:

```text
correctionX = clamp(−biasX, −0.08, +0.08)
correctionY = clamp(−biasY, −0.08, +0.08)
```

The correction is applied only when **at least three of the five points** produced valid measurements. It is added to subsequent gaze predictions, and the corrected coordinates are clamped to the normalized screen bounds **[0, 1]**.

### 3.2.5 Recovering from Error

The recovery feature explains tracking problems and lets users choose how to continue. Missing face or eye detection is not interpreted as user inactivity, fatigue, or an intention to pause.

Tracking status and feedback

The app distinguishes between:

- Missing face or eye detection.
- Missing calibration or unavailable gaze coordinates.
- User-paused controls.
- Camera, permission, and accessibility errors.
- Delayed or missing camera results.

During normal tracking, no additional status banner is displayed. Problem states use short text messages in the existing overlay. Ordinary blinks and winks remain part of gesture handling and are not classified as detection loss.

Action | Behavior
-- | --
인식 문제 해결하기 | Opens the recovery screen with the current status and relevant guidance.
잠시 쉬기 | Pauses interaction controls and clears the help card and timer. Users explicitly resume through Home or the tracking notification.

The timer requires calibrated tracking and active interaction controls. It does not run while tracking is stopped, controls are paused, calibration is active, or another NoTouch input flow owns control. Camera errors and missing camera results are handled separately.

The help card appears after approximately 20 seconds of continuous eligible recognition loss, based on fresh camera observations. It appears once per continuous detection-loss episode.

Users may ignore it without selecting a button. When valid tracking remains stable for two seconds, the card closes and the loss interval resets. Camera silence is not counted as recovered tracking and must not dismiss the card as a successful recovery.

Selecting `잠시 쉬기` is different from automatic help-card dismissal. Once controls have been explicitly paused, fresh eye detection alone must not resume them.

The recovery screen provides:

- Lighting, camera-obstruction, and face-position guidance for missing detection.
- Relevant settings or camera-restart paths for confirmed execution errors.
- 다시 보정하기 when the camera is running and fresh eye features are available.

Recalibration starts only after explicit user selection. If its prerequisites are unavailable, the button is disabled with an explanation.

Recovery controls support touch and, when valid gaze is available, the existing one-second dwell selection. Without usable gaze, users may need touch assistance.

Input safety and cleanup

Invalid input resets pending dwell selection and prevents new gaze clicks or scrolling. Input time accumulated before detection loss is not reused after recovery.

While the help card or recovery screen is active, background gaze interaction is blocked. Screen transitions cancel pending selections, and stale callbacks cannot reopen dismissed help or execute old actions.

Relevant timers, overlays, and pending interactions are cleared when tracking stops, controls pause, calibration starts, the service ends, or display conditions prevent tracking.

Help is also available from Home and the tracking notification, providing alternative access when an overlay is unavailable.

The ongoing notification includes help, pause/resume and stop actions. When controls are paused, it displays `조작 재개` and explains how to continue.

**Testing follow-up**

Cycle 2 feedback reported that tracking resumed before the participant could choose to rest. Alpha feedback asked whether reopening the app was the only way to resume.

The current two-second stable-recovery delay and notification resume path are documented implementation details. Their presence does not establish that the reported timing and discoverability problems have been resolved on the affected test build. Both paths require an explicit retest.

### 3.2.6 Texting

The reviewed implementation uses a non-focusable accessibility overlay alongside the external application's real editor and keyboard. Composition remains in that editor rather than in a separate NoTouch draft.

The main classes are `WritingController`, `NativeWritingPanel`, `WritingTarget`, `WritingPredictions` and the versioned candidate/insertion models.

**Entry and writing modes**

The controller observes the focused editable field while the keyboard is visible.

- In KakaoTalk, Samsung Messages and Google Messages, the assistance panel opens automatically.
- After the user closes it for the current field, `AI 텍스팅 열기` permits reopening.
- Other eligible applications show the explicit open button.
- NoTouch's own fields and password fields are excluded.

The current implementation binds the focused editable node rather than requiring the earlier app-specific field IDs or conversation-header fingerprint.

The panel provides `예측 후보`, `자주 쓰는 문장` and `닫기`.

**Phrase selection and personalization**

The current panel displays frequently used phrases as selectable cards. Selecting a phrase requests insertion into the bound editor.

The earlier phrase-personalization and separate direct-typing screens are not exposed by the reviewed panel. The presence of supporting or historical classes is not evidence that those screens remain part of the active workflow.

**Direct typing and editing**

Users type, delete and move the cursor through the external application's keyboard and editor. NoTouch gaze clicking can interact with that keyboard.

The current flow does not use the earlier separate jamo keyboard, independent NoTouch draft or 100-step draft undo stack. Message persistence and ordinary editing follow the external application's behaviour.

This design avoids maintaining two independent copies of the draft, but it leaves usability dependent on the external keyboard's target sizes and accessibility behaviour. Alpha feedback showed that this remains a major limitation.

**Target validation and insertion**

`WritingTarget` records the source package, window, editable-node identity, text and selection.

Before insertion, it checks that:

- The bound editor still exists and is focused.
- Its application window is focused.
- The current input focus refers to the same node.
- The current text and selection match the expected snapshot.
- Another insertion is not already pending.

Phrase insertion occurs after the end of the current selection, preserving the selected text. Candidate application additionally checks its expected text and replacement range.

The app reads the field again to verify the result, checking at 75 ms intervals for up to 1.5 seconds. It also attempts to place and confirm the resulting caret.

Results distinguish fully confirmed insertion, text-confirmed but incompletely confirmed caret state, rejected requests and uncertain outcomes.

An uncertain insertion is never automatically retried. The real editor remains visible for inspection, and the panel directs the user to check the result.

Accessibility reads and writes are not an atomic transaction with the external application. App-specific behaviour and concurrent changes therefore still require device testing.

**AI completion and candidate stability**

Each candidate carries its input version and replacement range. Word completion uses Hangul-decomposed prefix matching, while continuations only append text. Outdated candidates are rejected, and replacements are deferred during gaze or touch selection.

The current word-completion candidate construction appends a space after the completed word. Continuation text follows a separate append-only path. Alpha feedback about missing spaces therefore requires separate checks for word completion, continuation and phrase insertion rather than assuming one common fix.

Online prediction starts automatically while the panel is active and the service is available. The old in-app opt-in record is removed by the reviewed panel; a separate current AI-consent dialog must not be claimed.

The prediction input uses the current editor text when the caret is at the end. Candidates are validated against the current text/version before application.

Network or provider failure must not clear the real editor or send a message. Direct typing remains available through the external keyboard.

Participants must be informed before testing that prediction processes editor text through the relay and AI provider. Synthetic test conversations are used for evaluation.

**Gaze control, recovery, and shutdown**

Buttons use the existing one-second dwell selection. Invalid gaze resets dwell timing, continued fixation does not repeat selection, and screen transitions require gaze to leave the buttons before rearming.

Panel-local selection consumes the relevant interaction so a selected card does not also activate a control underneath it. Outside the panel, the real keyboard retains normal gaze click handling.

Closing the panel cancels its prediction activity and releases the bound editor. It does not send the message. Sending remains an explicit action in the external application.

The current panel does not preserve a separate unapplied NoTouch draft or expose the earlier draft-recovery confirmation flow.

**Compatibility and acceptance limits**

Automatic opening for three messaging packages does not establish compatibility with every version of those applications. The explicit open path for other fields likewise requires testing by application, keyboard and device.

All four alpha participants abandoned the combined message task, primarily reporting difficulty selecting keyboard keys. Candidate usefulness and successful insertion cannot by themselves establish hands-free message completion.

### 3.2.7 Calibration and Gaze Accuracy — Iteration 4

**Historical scope:** this subsection preserves the v29 design and evidence limits recorded for Iteration 4. References to the “current” flow, thresholds and diagnostics within this subsection apply to that version. The reviewed Iteration 5 design is documented in Section 3.2.8.

Owner: Kim Gyulim. Updated: 2026-11-20.

Related [calibration requirements](Requirements-and-Specifications#calibration-quality-and-diagnosis--iteration-4-contribution) and [acceptance evidence](Testing-Documentation#calibration-follow-up--iteration-4-v29) distinguish implemented behavior from pending device validation.

#### Scope and implementation reference

This contribution covers personal calibration, gaze stability and diagnosis of inaccurate predictions. Text-entry has been reassigned and is outside this contribution.

- Branch: [`gaze-tracking-improvements`](https://github.com/snuhcs-course/swpp-2026-project-team-17/tree/gaze-tracking-improvements)
- Implementation reference: [`0b65352`](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/0b65352), APK v29.
- [Download the v29 test APK](https://drive.google.com/file/d/1GTfUeOlvOmeWxU4NBA6mwk80Vl0pI5Nm/view)

**Status:** implemented with automated verification; physical-device accuracy validation of v29 is pending. This is a branch-specific contribution, not a claim that the team baseline or main already includes these changes. The team's existing nine-point calibration documentation and UAT records refer to a different implementation and must not be combined with v29 results without identifying the tested build.

#### Implemented behavior and dependencies

CameraX captures front-camera frames. MediaPipe detects face, eye and iris landmarks, providing regions and tracking information. The pretrained iTracker model uses face/eye crops and a face grid to produce a raw two-dimensional gaze estimate. A personal affine regression maps that estimate to normalized screen coordinates. Stabilization then produces the displayed pointer, with input-validity checks before interaction.

The Android implementation uses CameraX, MediaPipe Tasks Vision and OpenCV DNN to execute the bundled Caffe iTracker model locally. This core pipeline does not require an LLM API or network connection. Calibration fits the small coordinate mapping; it does not retrain iTracker or MediaPipe. Head-pose information is available for diagnostics, but arbitrary head movement and distance changes are not established as compensated successfully.

The current flow retains the pre-calibration face/iris measurement step, followed by five calibration targets. The pretrained model weights remain fixed. An accepted mapping is held in the current tracking session; persistence across a stopped/restarted service is not promised by this version.

#### Iteration 4 changes and intended effects

| Change | Reason and expected effect | Evidence limit |
|---|---|---|
| Stabilization from v28: median/time-based smoothing and spike confirmation | Reduce visible jitter and isolated coordinate jumps; uncertain input should not immediately trigger actions. | Filtering cannot correct systematic gaze-estimation errors. No measured human accuracy gain is claimed. |
| Fit multiple observations per calibration target | The previous implementation reduced each fixation to one median anchor, concealing within-fixation noise. Keeping samples exposes unstable estimates. | Noisy model output can still prevent usable calibration. |
| Separate later samples for temporal validation | Avoid accepting a mapping based only on the points used to fit it. | These are later samples at the same targets, not unseen spatial targets or independent users. |
| Check mapped jitter and validation error before activation | Reject a fit that amplifies raw fluctuations or fails to map held-out samples consistently. | Thresholds are engineering gates, not demonstrated usability guarantees. |
| Explicit calibration failure report | Explain rejection and distinguish whether a previous session mapping remains available. | Device-level UI and recovery verification is still required. |
| Raw/mapped/filtered diagnostics | Determine whether instability starts in iTracker output, is amplified by calibration, or appears later. | Actual S23 recordings are still needed to establish the user's root cause. |

No additional smoothing filter was introduced or tuned in v29.

##### Calibration fitting and acceptance logic

For the normal five-target collection, the audit retains the last 22 valid samples at each target. The first 14 samples per target fit the affine mapping; the remaining eight validate it. Targets contribute equal numbers of observations. Ridge regularization scales with training-row count (`0.006 × n`). The audit helper also supports groups with 20–21 samples, with correspondingly fewer validation samples; it rejects groups below 20.

All three quality conditions must hold:

| Metric | Current acceptance limit |
|---|---|
| Largest within-target mapped RMS jitter | ≤ 0.08 |
| Temporal-holdout RMS target error | ≤ 0.12 |
| Temporal-holdout P90 target error | ≤ 0.20 |

Metrics use normalized screen coordinates, not degrees of visual angle or measured millimetres on the display. A rejected candidate does not replace the previous in-memory mapping. If no prior mapping exists, rejection must not be described as successful calibration.

#### Usage and diagnostic procedure

1. Place the phone steadily in portrait orientation, enable the required camera/overlay/accessibility permissions and start tracking.
2. Complete the face/iris measurement and follow the five calibration targets with open eyes. Record any prompts, retries or failure messages.
3. If calibration fails, read the quality report and retry under stable viewing conditions. Completing collection alone is not proof of accurate pointing.
4. For unstable pointing, open **Home → settings/developer → 시선 원인 진단 · 6초 고정 응시**. Look at the stationary centre target: one second is used for settling and five seconds for measurement. The pointer and actions are suppressed during the measurement.
5. Use **진단 결과 공유** to share the numeric report when needed. The diagnostic can also run without an accepted mapping to inspect raw iTracker output alone. It does not automatically change calibration.

The app stores `last-calibration-audit.json` and `last-gaze-diagnostic.json` in app-private storage. Reports separate raw gaze, unclipped mapped coordinates and filtered coordinates, with timing and available head-pose information. They do not contain camera images or upload automatically.

### 3.2.8 Calibration and Gaze Processing — Iteration 5

**Implementation reference:** v76 / [`8a1c8e8`](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/8a1c8e8).

The active path uses CameraX, MediaPipe eye/iris features, a personal screen mapping and gaze stabilization. It does not run the historical iTracker/OpenCV inference path.

#### Nine-target collection

`ScreenCalibration` defines the following normalized targets:

| Order | Position |
|---|---|
| 1 | Centre: (0.50, 0.50) |
| 2 | Left: (0.08, 0.50) |
| 3 | Right: (0.92, 0.50) |
| 4 | Top: (0.50, 0.08) |
| 5 | Bottom: (0.50, 0.92) |
| 6 | Top-left: (0.08, 0.08) |
| 7 | Top-right: (0.92, 0.08) |
| 8 | Bottom-right: (0.92, 0.92) |
| 9 | Bottom-left: (0.08, 0.92) |

Settling begins after the target is actually presented. The collection waits 600 ms before accepting target samples.

Each target collects 24 valid observations, separated by at least 50 ms. Closed, missing or invalid eye input does not count as a valid sample. An interruption adds a settling interval on return; a prolonged interruption clears the current target's partial sample buffer.

A separate mandatory face-alignment stage is not part of this flow.

#### Fitting and internal validation

For each target:

- The first 16 samples provide training observations.
- A robust median feature anchor represents that target.
- The remaining eight samples support internal temporal validation.

`GazeModel.fit` fits the personal mapping. The calibration review reports normalized RMS error and the largest per-target mean validation error and identifies the worst target.

These are later samples at the same calibration locations. They are not an independent spatial accuracy evaluation or a task-completion measure.

Unlike the historical v29 design, this review does not apply the same universal RMS/P90 rejection thresholds. If a model is available, the user can inspect the report and explicitly choose to apply it. If fitting fails, the application offers remeasurement.

#### Review and retry

The result screen provides:

- Apply the available model.
- Remeasure the indicated worst target.
- Restart all nine targets.

Remeasuring one target retains the other target groups and recomputes the result.

`TrackerState` uses a calibration-session identifier. Only the current session can apply a result, preventing an outdated collection from replacing the active model.

A cancelled or unsuccessful recalibration retains any previous in-memory model. The active application path does not establish persistent model restoration after process termination. Saving a report does not provide that functionality.

#### Gaze continuity and invalid input

`GazePipeline` separates the displayed pointer from action eligibility.

- Stale or out-of-order input is rejected for interaction.
- Eye reopening receives a short settling interval.
- Short interruptions can retain filter history without authorizing actions from the old coordinates.
- Display coordinates are bounded to the screen.
- Only valid tracking input can advance normal interaction.

This is relevant to alpha reports of cursor jumps after blinking or apparent recalibration. A filter-state reset is not itself a new calibration, and the reported behaviour does not establish the root cause.

The current design requires a controlled reproduction with the exact APK, fixed phone/face position and known targets before claiming that this issue is resolved.

#### Evidence limits

Cycle 2 marks all eight calibration checks Accepted, but its clicking and text-entry checks were rejected. Alpha participants also reported unstable or difficult selection after calibration.

Therefore:

- Completing calibration does not demonstrate practical pointing accuracy.
- Same-target validation error does not establish small-keyboard usability.
- Smoothing does not establish correction of systematic bias.
- Arbitrary head-motion and distance compensation are not verified capabilities.
- Independent target selection and end-to-end tasks remain necessary.

#### Final submission update — calibration and shared selection (11 December 2026)

Owner: Kim Gyulim. This update describes the calibration and shared selection contribution in [main at `378bba9`](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/378bba9). The preceding v76 description is retained as history; the changes below supersede its affected behavior. Text-entry UI, tutorial redesign, navigation and recovery remain their respective owners' scope.

**Personal mapping and coordinate contract**

The active path is CameraX → MediaPipe landmarks → eye-relative features → separate left/right affine mappings → binocular fusion → display stabilization → interaction validity checks. iTracker, infrared-camera input, a second retargeting procedure and learned head-motion correction are not active stages of this path.

[LandmarkFeatures](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/app/src/main/java/dev/gazedot/LandmarkFeatures.kt) projects each iris center relative to its eye-corner midpoint onto the corner axis and its perpendicular, normalizing by eye width. Both eyes use the same image-axis convention. This reduces direct sensitivity to image translation and scale; it does not establish compensation for arbitrary head rotation, perspective or detector error.

The nine targets are defined within the calibration view. Their actual on-screen pixel positions include the view origin and are normalized by full-display dimensions before fitting. Overlay rendering converts the resulting full-display coordinates back into its own view coordinates. A calibration target at 92% of the content view is therefore not assumed to be at 92% of the physical display.

Each eye uses an existing affine mapping over standardized horizontal/vertical features, with ridge regularization. The first 16 samples per target supply equal-weight median anchors and training observations; the final eight remain outside fitting and weight selection. No new nonlinear mapping model was added.

For each screen axis, [GazeMath](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/app/src/main/java/dev/gazedot/GazeMath.kt) combines the two predictions as follows:

```text
prediction = w * leftPrediction + (1 - w) * rightPrediction
w = clamp(sum((target - rightPrediction) * (leftPrediction - rightPrediction))
          / sum((leftPrediction - rightPrediction)^2), 0, 1)
```

The existing blend now minimizes training-target error directly, including correlated residuals between eyes. Nearly identical predictions use equal weights. This replaces inverse individual-error weighting; it neither increases screen sensitivity nor adds a model. Weights are fixed during use, and ordinary gaze samples do not retrain or recenter the mapping.

**Eye validity, continuity and target selection**

- With low independent blink scores, visible eyes use the same geometric visibility floor before and after a natural open-eye baseline is learned. Previously, a wide-open baseline could cause the same narrowed-eye input to change from OPEN to CLOSED, excluding downward-gaze samples. Actual blink/wink evidence still uses the personal classifier.
- The existing display interpolation is retained. After a coordinate gap greater than 150 ms, the filter advances by one normal 66 ms interval instead of treating the whole gap as observed motion. Short-gap history retention does not authorize actions from missing data.
- Shared external dwell may pause for up to 200 ms on applicable short interruptions. A small departure into nearby empty space can pause, but a different identified target starts a fresh dwell. Missing time does not earn progress. Long loss cancels selection.
- Accessibility content notifications revalidate the current target instead of unconditionally cancelling dwell. Target bounds/identity and local text fingerprints detect changed controls or suggestions. Those fingerprints stay local.
- The calibration preparation dialog gives a suggested 30–50 cm starting distance and lighting/eyewear guidance. This is not a runtime distance gate or an accuracy guarantee.

These changes are implemented in [EyeObservation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/app/src/main/java/dev/gazedot/EyeObservation.kt), [GazeStabilizer](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/app/src/main/java/dev/gazedot/GazeStabilizer.kt), [InteractionEngine](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/app/src/main/java/dev/gazedot/InteractionEngine.kt) and the shared accessibility target lookup. They do not imply that every panel-specific dwell implementation has identical behavior.

**Integration and evidence**

| Contribution | Main integration | Verification and limit |
|---|---|---|
| v77 blink continuity, dwell pause, target revalidation and preparation guidance | `2968a47` | 281 JVM tests and debug build passed at that integration; no physical accuracy result inferred. |
| Baseline-independent downward-gaze visibility | `128b00f` / v80 | The regression case changed from OPEN-versus-CLOSED failure to pass; full suite 282 passed. |
| Target-optimal binocular blend | `3a644e8` / v81 | Correlated-error regression reproduced the old error and passed after the change; full suite 283 passed. |
| Restore lower scroll band above navigation | `64dd983` / v82 | Restored position calculation from `a8837e5`; band/navigation separation tested; full suite 284 passed. Gaze mapping unchanged by this restoration. |

The subsequent navigation/recovery merge `378bba9` retains these contributions and adds other owners' changes. The latest documented suite contains 300 JVM tests; the counts above are historical runs, not additive feature totals. APK versionCode alone is insufficient because the subsequent merge retained versionCode 82: record the source commit and APK hash with every test.

Regression tests demonstrate specific software behavior using controlled inputs. They do not establish that real-user bias, jitter or edge reachability is resolved. The latest reported owner symptoms include positional mismatch and limited lower-screen reach. No matched device retest after the final mapping changes is recorded here. The agreed target of at least 95% of evaluated samples within 5% of screen width remains unverified; use full-display pixel distance for that criterion, not an unscaled mixture of normalized X and Y errors.

### 3.2.9 Telemetry and Reliability Instrumentation

#### Collection architecture

`NoTouchTelemetry` centralizes custom events, maintains recent local records and forwards supported data to Firebase Analytics. Crashlytics records supported fatal Java/Kotlin and native failures.

`TelemetryMetrics` derives stable feature-usage and response-time events from the underlying application events, avoiding additional usage counts for every intermediate callback.

The reviewed implementation includes:

| Event or mechanism | Purpose | Interpretation |
|---|---|---|
| `feature_usage` | Counts requests grouped by feature and build. | A request is not a successful user task. |
| `response_time` | Records operation, duration and result. | Report by operation and outcome; include failures. |
| `calibration_start` | Records a calibration run starting. | Starts may not reach review or application. |
| `calibration_review` | Records reaching the review and candidate availability. | A review is not proof of accurate pointing. |
| `calibration_apply` | Records whether a model was applied. | Application is not an independent accuracy result. |
| `control_result` | Records gesture-request and terminal technical outcomes. | A completed callback does not prove intended UI activation. |
| `gaze_sample` | Records sampled eye/tracking state, estimated coordinates and latency. | Estimated coordinates are not ground truth. |
| `gaze_window` | Aggregates tracking availability and latency. | Window-level and event-level statistics must not be conflated. |
| Crashlytics/NDK | Captures supported crash reports and metadata. | Report receipt and symbol detail depend on configuration and runtime evidence. |
| ANR session uploader | Aggregates eligible process sessions and ANR terminations. | Its denominator and coverage differ from Play and other ANR metrics. |

The local export retains the latest 300 events in memory. It is a recent diagnostic snapshot, not a complete durable session archive.

Firebase initialization depends on the APK's configuration. An APK can build without `app/google-services.json`; that does not establish Firebase event delivery.

#### ANR termination aggregation

The v66-and-later uploader uses Android 11+ `ApplicationExitInfo.REASON_ANR` on a subsequent launch to associate an ANR termination with a recorded process session.

The path is:

```text
Local process-session ledger
    -> authenticated /v1/telemetry/sessions upload
    -> atomic Redis aggregation
    -> private telemetry dashboard
```

The observed KPI is:

```text
ANR-terminated process sessions
--------------------------------
Uploaded eligible process sessions
```

The target is below 1%, grouped by build and session-start date in Asia/Seoul.

The app retains at most 128 local session records from the last 30 days and attempts upload on startup and every 15 minutes while running. Failed uploads retry later.

Uploads use the existing per-installation Keystore authentication. Aggregation deduplicates retried sessions and permits a recorded session to be upgraded to ANR once without downgrading it later.

The dashboard requires a separate private read token. Credentials must not be included in public documentation or the APK.

This path reuses the relay and Redis and does not depend on completing the optional BigQuery aggregation route.

**Coverage limits**

The measurement can miss:

- ANRs that recover without terminating the process.
- OS exit history that is no longer available.
- Sessions that remain offline or are not uploaded.
- Apps that are never reopened after termination.

No eligible records means insufficient evidence, not a 0% ANR rate. Recent periods remain provisional because later uploads can update them.

The Firebase/Crashlytics session KPI and Google Play's user-based ANR rate are different metrics and must not be combined with this process-session measure.

#### Metrics linked to user stories

| User story | Automatically supported evidence | Additional evaluation |
|---|---|---|
| Onboarding and calibration | Tracking/calibration starts, review and application events. | Independent setup completion, actual time, retries and assistance. |
| Clicking | Usage, dispatch outcomes and technical duration. | Intended target, actual UI result, unwanted selections and task time. |
| Scrolling | Usage, gesture outcomes, tracking state and duration. | Intended direction, actual content movement and screen compatibility. |
| Text entry | Panel use, insertion requests/results and prediction timing. | Correct message text, useful candidates, editing effort and confirmed sending. |
| Recovery | Supporting tracking and error information. | Recovery outcome, time, pause/resume understanding and assistance. |
| Reliability | Crash reports and eligible ANR session aggregation. | Participant-observed interruptions and collection coverage. |

Task success, unintended actions, prediction usefulness and confirmed message delivery are not fully inferred from the current technical events. Structured task forms and timers provide those outcomes.

#### Privacy and collection control

Custom telemetry does not deliberately include camera images, audio, message text, external-app labels/package names, landmark features or API keys. It does include estimated gaze coordinates and technical timing.

Crashlytics additionally collects exception messages, stack traces and standard device/app/session metadata. These SDK reports must be included in the collection disclosure.

The separate ANR endpoint receives random session identifiers, build numbers, session-start timestamps and an ANR-termination flag. It does not receive the gaze samples or editor text used by other application paths.

Telemetry is enabled by default unless an earlier opt-out is saved. The collection switch persists and controls the supported analytics, crash and ANR collection paths. Opting out does not delete data already uploaded.

AI text prediction is a separate data flow: active editor text is sent for prediction while the panel is active. Disabling usage telemetry must not be described as disabling that prediction flow.

#### Verification status

Earlier implementation checks and operational notes are recorded in [the repository telemetry documentation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/8a1c8e8/docs/telemetry.md).

Those records belong to their stated builds and dates. They are not a fresh verification of v76 or proof that current participant data has arrived.

Before reporting live metrics, the team must verify:

1. The distributed APK includes the intended Firebase configuration.
2. Ordinary feature and response events arrive with the correct build.
3. Collection disablement persists.
4. Supported crash and real OS ANR reports can be received on a disposable test build/device.
5. Intentional test failures are excluded from release KPIs.
6. The ANR dashboard has eligible records with the expected numerator and denominator.

### 3.2.10 Decisions and Follow-up from Testing

#### Evidence considered

Cycle 2 UAT contains one completed tester sheet dated 2026-11-23 on an S23. After excluding the unrelated GPS example, 33 of 55 checks are marked Accepted and 22 Rejected.

Several rejected downstream checks follow a report that inaccurate gaze control made further testing difficult. The recorded verdicts are preserved, but they must not all be interpreted as independently reproduced defects.

Alpha testing contains four participant sheets dated 2026-11-30 to 2026-12-01.

| Scenario | Success — unaided | Success — with difficulty | Failed — gave up |
|---|---:|---:|---:|
| S1 Tutorial and calibration | 0 | 2 | 2 |
| S2 Gaze clicking | 0 | 3 | 1 |
| S3 Scrolling | 2 | 1 | 1 |
| S4 Messaging | 0 | 0 | 4 |
| S5 Recovery | 4 | 0 | 0 |

The four SUS scores are 72.5, 65, 80 and 35, with a mean of 63.1 out of 100.

These results motivate the following design priorities. The exact test APKs were not recorded sufficiently to establish that every finding concerns v76 or that a current code change occurred after a particular report.

#### Findings, implementation and remaining actions

| Finding | Relevant implementation or design decision | Remaining verification |
|---|---|---|
| Home-screen content shifted when detection status changed. | A fixed-height home status area was introduced in the reviewed history. | Repeat blinking and detection changes on the distributed build and confirm stable layout. |
| Tutorial instructions and wink requirements did not consistently match the interaction. | v76 uses edge bars in both the service and tutorial. | Confirm matching instructions and four-direction completion on a physical device. |
| Lower scrolling was difficult and could select tutorial skipping instead. | The lower bar uses a navigation-aware region; tutorial movement and completion are tracked. | Reproduce the original failure, check hit-region conflicts and verify completion separately from skipping. |
| Leaving the tutorial could prevent return. | Tutorial re-entry remains a follow-up usability requirement. | Verify return/restart paths and document the actual behaviour. |
| Blinking or apparent recalibration shifted the cursor towards the centre. | The current pipeline separates filtering, calibration state and action validity. | Record raw/mapped/filtered behaviour with the exact APK; do not assume the reported cause. |
| Small or closely spaced controls were difficult to select. | Dwell identity and cancellation are implemented, but do not establish accurate targeting. | Repeat controlled large/small-target and neighbouring-control trials. |
| All four alpha participants abandoned message composition. | The current design uses the external keyboard with prediction and phrase assistance. | Prioritize selection usability and repeat the complete messaging task. |
| Candidate insertion could omit spacing. | Word completions append a space; continuations and phrases use different paths. | Test each insertion path with the reported Korean examples and inspect final editor text. |
| Recovery could happen before the user chose to rest. | Help dismissal waits for two seconds of stable tracking; explicit pause requires explicit resume. | Verify timing and whether users understand and can select the intended option. |
| Resuming after rest was unclear. | The notification provides `조작 재개`. | Test discoverability and successful resume without developer explanation. |

A change is not marked resolved solely because related code exists. Closure requires the original reproduction, a linked fix/build and a recorded retest.

#### Beta testing adjustments

The [Beta Testing Plan](Beta-Testing-Plan) remains the location for the detailed procedure. Its next revision must reflect:

- A version-matched APK, task card and permission guide.
- Resolution and verification of blocking tutorial and core-control issues before further affected beta tasks.
- Separate reporting of independent success, success with difficulty, assistance and abandonment.
- Actual task times rather than scenario estimates.
- Separate content-scroll and system-gesture checks.
- A fixed S2 task: the alpha Team Info sheet describes a music task, while participant sheets describe a map task.
- A record of how participants proceed after tutorial failure or skipping.
- Verification of telemetry receipt before interpreting missing events.
- The implemented ANR session-upload path and its coverage limits.
- Preservation of original beta targets and dated explanations for any changes.

The alpha results do not establish success against the beta thresholds. In particular, four unaided recovery completions do not establish reliable clicking or message composition.

#### Remaining work and schedule dependencies

| Work item | Completion evidence |
|---|---|
| Reproduce and address inaccurate selection and cursor-shift reports. | Exact APK/device/conditions, before-and-after observations and controlled target results. |
| Resolve blocked tutorial paths. | Four-direction movement, completion, skipping and re-entry results. |
| Improve and verify messaging usability. | Correct composition, editing, candidate application and explicit sending of the scripted messages. |
| Verify recovery guidance and pause/resume. | Recorded timing, explicit pause persistence and independent resume. |
| Verify telemetry delivery. | Build-specific received events/reports and eligible ANR aggregation records. |
| Conduct affected regression and beta scenarios. | Participant-level outcomes, actual times, unintended actions and assistance. |

Owners, planned dates, dependencies and actual completion dates must be recorded in the project schedule. They are not inferred from implementation history.

## 3.3 Design Patterns

### Observer-Based State Updates

`TrackerState` exposes listener and observer registration. Tracking, tutorial, overlay and writing components react to shared state changes rather than independently interpreting unrelated copies of tracking status.

This supports cancellation and UI updates when controls pause, calibration starts, recovery opens or input ownership changes.

The shared state is accessed on the main thread. Camera processing publishes results for main-thread consumption.

### Explicit State and Input Ownership

Interaction eligibility is represented through explicit state such as:

- Tracking running or stopped.
- Controls active or paused.
- Calibration collecting or idle.
- Recovery help visible or opening.
- Writing input ownership.
- Fault and pending-signal state.

`externalActionsAllowed()` combines these conditions before global actions. This prevents a displayed pointer or an old callback from bypassing the current interaction state.

Calibration-session identifiers and help-generation checks reject outdated asynchronous results.

### Separation of Acquisition, Interpretation and Dispatch

The implementation separates:

1. Camera acquisition and landmark observations.
2. Personal mapping and gaze stabilization.
3. Dwell/scroll interpretation.
4. Accessibility action dispatch.
5. Technical telemetry.

`ScreenCalibration` and interaction logic are separated from much of the Android UI, permitting focused JVM tests. Device-dependent accuracy and external-app behaviour still require physical-device testing.

### Snapshot Validation for External Text

`EditorSnapshot` and `InsertionPlan` represent the expected editor state and intended change. `WritingTarget` validates the bound field before applying the plan and reads it again afterwards.

Versioned prediction candidates add a further guard against stale text replacement. Uncertain writes are not retried automatically.

This is defensive validation across an external process boundary, not an atomic transaction or a guarantee of compatibility with all editors.

### Bounded Buffers and Idempotent Aggregation

Recent local telemetry is bounded to 300 in-memory events. The ANR session ledger is bounded by count and age.

Server aggregation deduplicates retry uploads and prevents repeated counting of the same process session or ANR upgrade. This permits retries without interpreting every network attempt as a separate usage session.