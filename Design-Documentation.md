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
* [3.2.7 Calibration and Gaze Accuracy](Design-Documentation#327-calibration-and-gaze-accuracy--iteration-4)
* [3.2.2 Design Patterns](Design-Documentation#33-design-patterns)

# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| Rev.1.0 | 2026.10.09 | Initial Version; Related research on calibration pipeline design |
| Rev.2.0 | 2026.10.23 | Branch descriptions, high-level architecture, pipeline, tech-stack added |
| Rev.3.0 | 2026.11.20 | Added retargeting design and algorithm analysis, including target sampling, global bias correction and application limits; improved formatting of the Enlarge and retargeting sections. |

| Rev.3.1 | 2026.11.20 | Documented Gyulim's five-target iTracker calibration, quality gates and raw/mapped diagnostics, with branch and evidence limits. |

# 2. Branch Description
Since the last iteration, branches were created for developing features and front-end. No merging has yet been done because all branches are still under development/ just finished development. Merging will be done starting in the next iteration. Current branches and states are as follow:

| Branch | Main Contents | Clicking | Scrolling | App Tutorial | Retargeting | Text-Entry | 
|---|---|:---:|:---:|:---:|:---:|:---:|
| `main` | Initial baseline UI, camera setup, and calibration | ❌ | ❌ | ❌ | | |
| `feature/home-screen` | Refined home screen based on the Figma design; app tutorial; baseline camera setup and calibration | ❌ | ❌ | ✅ | | |
| `feature/gaze-dwell-click` | Refined home screen, baseline camera setup and calibration, and gaze dwell-click | ✅ | ❌ | ❌ | | |
| `home-gaze-integration` | Integrate the whole end-to-end pipeline, add more features including advanced scrolling, re-calibratration | ✅ | ✅ | ✅ | | |
| `gazecapture-experiment` | An experimental gaze-estimation branch integrating the pretrained GazeCapture iTracker model into the existing home screen, nine-point calibration, and tutorial flow.  | only in tutorial | ❌ | ✅ | | | | 
| `feature/retargeting` | After calibration is completed, and before heading towards tutorial, users complete retargeting and gaze correction is added from there.  | ✅ | ✅ | ✅ | ✅ | ❌ |
| `evaluation/clicking` | Evaluate clicking accuracy through time, location, and button sizes  | ✅ | ✅ | ✅ | ❌ | ❌ |
| 'feature/recovering-from-error' | Help user recover from eye-tracking error state. | ✅ | ✅ | ✅ | ❌ | ❌ |
| 'feature/texting' | Users can compose messages through gaze or touch using preset phrases, Korean typing, and optional AI suggestions. | ✅ | ✅ | ✅ | ✅ | ✅ | 



# 3. System Design
## 3.1 System Architecture
### 3.1.1 High-level Architecture
<img width="520" height="240" alt="image" src="https://github.com/user-attachments/assets/eec10309-e82c-4b76-b272-9ac56311152a" />

### 3.1.2 Technology Stack & Libraries
* **Platform:** Android
* **UI:** Native Android Views built with Kotlin
* **Camera:** CameraX
* **Face and eye landmarks:** MediaPipe Tasks Vision

## 3.2 Design Details
### 3.2.1 Gaze-dwell Algorithm
<img width="100%" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/193a2a4d-07e9-4955-bf2a-be18a452f645" />

### 3.2.2 Scrolling
A wink toggles scroll mode, changing the cursor from red to blue. The screen is divided into directional zones: the outer thirds control up, down, left, and right scrolling, while the center acts as a neutral zone. Holding gaze in a directional zone for 350 ms triggers scrolling, which repeats at intervals of at least 1.1 seconds. Clicking is disabled during scroll mode to prevent accidental selections. A second wink exits scroll mode.

### 3.2.3 Enlarge Feature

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
 The card appears once per continuous detection-loss episode. Users may ignore it without selecting a button. When detection recovers, the card closes and the loss interval resets.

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



### 3.2.6 Texting

Text entry uses a touchable accessibility overlay and maintains a separate NoTouch draft. This separates composition and correction from changes to the original message field.

**Entry and writing modes**
 When an eligible message field is focused, the app offers Write with NoTouch. On entry, it records the source package, window, input node, conversation-header fingerprint, existing text, and selection positions.
 The user then chooses between frequently used phrases and direct typing. These modes use separate screens, with Turn off NoTouch writing available at the top.
Phrase selection and personalization
Six phrases are stored in a fixed 2×3 layout. Selecting a card requests insertion into the original field. Personalization replaces one selected card using a prepared phrase or custom text of up to 200 characters.
 Changes are saved locally without changing card order. Canceling preserves the previous phrase, and editing does not modify the external message field.

**Direct typing and undo**
 The keyboard displays individual Korean consonants and vowels without jamo-group selection. Its layout adjusts between one and four columns according to screen width and font scale.
 The Hangul composer handles syllable composition, compound vowels, final consonants, and deletion. Each draft change advances an input version and records an undo snapshot, retaining up to 100 steps. The external field changes only when the user selects Add to input field.

**Target validation and insertion**
Before insertion, the app checks that the original target, text, and selection remain valid. Selected text is preserved by inserting after the selection’s end.
The app reads the field again to verify the result, checking at 75 ms intervals for up to 1.5 seconds. Overlapping requests and insertions within one second of the previous attempt are blocked. If the result is uncertain, the draft is retained without automatic reinsertion.

**AI completion and candidate stability**
 Each candidate carries its input version and replacement range. Word completion uses Hangul-decomposed prefix matching, while continuations only append text. Outdated candidates are rejected, and replacements are deferred during gaze or touch selection.
 The client uses a five-second prediction timeout. Failures preserve the draft and leave direct typing available. Online use requires consent, and only draft text is sent as user content.

**Gaze control, recovery, and shutdown**
Buttons use the existing one-second dwell selection. Invalid gaze resets dwell timing, continued fixation does not repeat selection, and screen transitions require gaze to leave the buttons before rearming.
 While writing, background gaze clicks, scrolling, and dictation are blocked. Exiting dismisses the overlay, cancels pending prediction activity, and preserves unapplied drafts. Recovery requires user confirmation, particularly when an earlier insertion could not be verified.


### 3.2.7 Calibration and Gaze Accuracy — Iteration 4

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

## 3.3 Design Patterns
Not available yet—will be added in Iteration 5 as instructed
