# NoTouch

## Table of Contents

* [1. Document Revision History](#1-document-revision-history)
* [2. Project Abstract](#2-project-abstract)
* [3. Customer](#3-customer)
* [4. Competitive Landscape](#4-competitive-landscape)
* [5. Functional Requirements](#5-functional-requirements)
  * [5.1 User Stories](#51-user-stories)
    * [5.1.1 Onboarding and Setup](#-onboarding-and-setup)
    * [5.1.2 Calibration quality and diagnosis — Iteration 4 contribution](#calibration-quality-and-diagnosis--iteration-4-contribution)
    * [5.1.3 Calibration quality and review — Iteration 5](#calibration-quality-and-review--iteration-5)
    * [5.1.4 Clicking](#-clicking)
    * [5.1.5 Scrolling](#-scrolling)
    * [5.1.6 Text-entry](#-text-entry)
    * [5.1.7 Recover from Error](#-recover-from-error)
    * [5.1.8 Usage Data and Telemetry](#-usage-data-and-telemetry)
* [6. Non-Functional Requirements](#6-non-functional-requirements)
  * [6.1 Iteration 5 Measurement and Evaluation](#61-iteration-5-measurement-and-evaluation)
  * [6.2 Privacy and Data Collection](#62-privacy-and-data-collection)
* [7. User Interface Requirements](#7-user-interface-requirements)
  * [7.1 Home Screen & Calibration Workflow](#-home-screen--calibration-workflow)
  * [7.2 Clicking](#-clicking-1)
  * [7.3 Scrolling](#-scrolling-1)
  * [7.4 User assisting tool](#user-assisting-tool)
  * [7.5 Text-entry](#-text-entry-1)
  * [7.6 Recovery and Pause](#-recovery-and-pause)
  * [7.7 User Intent Prediction](#-user-intent-prediction)
* [8. Iteration 5 Implementation and Verification Status](#8-iteration-5-implementation-and-verification-status)

# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| Rev.1.0 | 2026.10.09 | Initial Version; User stories, Acceptance Criteria, Wireframe, Use Case |
| Rev.2.0 | 2026.10.23 | Wireframe -> UI, User Interview Questions Added, User Stories for Onboarding Added |
| Rev.3.0 | 2026.11.06 | Added onboarding and setup/calibration acceptance criteria; clarified permissions, recalibration, saved-model reuse and calibration workflow. |
| Rev.4.0 | 2026.11.20 | Added target-user interview findings to Customer; structured and clarified acceptance criteria for onboarding, clicking, scrolling and text entry; documented scroll-mode behaviour and the Easy Control UI. |
| Rev.4.1 | 2026.11.20 | Added Gyulim's branch-scoped calibration quality, failure feedback and diagnostic requirements; distinguished v29 from the nine-point baseline. |
| Rev.5.0 | 2026.12.04 | Updated the specification against v76 / 8a1c8e8; revised calibration, edge-bar scrolling, native-editor text assistance and recovery requirements; added telemetry requirements and implementation/verification status informed by Cycle 2 UAT and alpha testing. |
| Rev 6.0 | 2026.12.13 | Updated the user interface to the most recent one |

# 2. Project Abstract

NoTouch is an Android prototype that explores hands-free smartphone interaction through gaze tracking. Designed for users who may have difficulty using touch controls, the system uses a smartphone’s front-facing RGB camera and MediaPipe facial and iris landmarks to estimate where the user is looking. After calibration, the estimated gaze position can control an on-screen pointer and support interactions such as dwell-based selection and gaze-based scrolling. The project focuses on making mobile interaction more accessible while addressing practical challenges such as pointer stability and changes in the user’s posture or distance from the device.

The Iteration 5 implementation integrates nine-point personal calibration, dwell-based clicking, four-direction edge-bar scrolling, tracking-recovery guidance, and text assistance using the external application's editor and keyboard. AI predictions and frequently used phrases assist composition; sending remains an explicit user action.

Cycle 2 UAT and alpha testing identified continuing difficulties with accurate selection, tutorial completion and message composition. Implemented functionality is therefore distinguished from verified usability. Evaluation results and unresolved issues are recorded in the [Testing Documentation](Testing-Documentation).

# 3. Customer

NoTouch is designed for people who have difficulty interacting with smartphones through touch, including people with limited hand mobility due to a disability, injury, or temporary condition. It may also help users whose hands are occupied and need a hands-free way to navigate their phones.

The initial target users are Android smartphone users who can use the front-facing camera and are comfortable looking at on-screen controls. NoTouch aims to make common interactions—such as selecting buttons and scrolling—more accessible through gaze.

In an interview, a participant with limited hand mobility described using her knuckles to tap, but experiencing fatigue during prolonged use. Limited reach and positioning constraints sometimes require assistance from others. She found voice assistants useful for basic tasks, but reported unreliable recognition during more complex interactions and app navigation. Sensitive tasks, including password entry, often still required manual input.

These findings support prioritizing reliable hands-free interaction that reduces physical effort and the need to repeatedly reach for the phone. They also identify safe, private entry of sensitive information as a user need to address in the text-entry requirements. The broader goal is to help users complete everyday smartphone tasks more independently and with less reliance on external assistance.

The current AI text-assistance implementation excludes password fields. The interview finding about sensitive input remains a user need, rather than a claim that NoTouch currently supports hands-free password entry.

Alpha participants reported target-user match scores of 2–3 out of 5. Their feedback informs usability improvements but does not establish accessibility effectiveness for people with motor impairments.

# 4. Competitive Landscape

| Features | No Touch | Apple Gaze Tracker | Siri | Others |
|----------|:--------:|:------------------:|:----:|:------:|
| In-app interaction | O | O | X | O |
| User-intent prediction | O | X | X | X |

# 5. Functional Requirements

## 5.1 User Stories

The following user stories and acceptance criteria define the intended behaviour of NoTouch. Test results, unresolved issues and implementation limitations are recorded in the [Testing Documentation](Testing-Documentation#4-acceptance-testing).

**Iteration 5 implementation reference:** APK v76, version `0.17.6-bar-tutorial`, source commit [`8a1c8e8`](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/8a1c8e8).

Unless explicitly marked historical, the requirements below describe the current product scope. A requirement's presence does not imply that device-level acceptance testing has passed.

### 🤗 Onboarding and Setup

**User stories**

> As a first-time user, I want the app to guide me through its key features when I open it for the first time, so I can understand how to use it without confusion.

> As a first-time user, I want to set up the app easily, so I can use the app without any issues.

**Acceptance criteria**

| Given | When | Then |
|---|---|---|
| NoTouch is opened before tracking has started. | The user views the home screen. | The interface presents camera startup, calibration and gaze testing in order. Start Camera is available; Start Calibration and Stop Tracking are unavailable until their prerequisites are met. |
| NoTouch is open and the camera has not been started. | The user selects Start Camera. | NoTouch guides the user through the required Android setup, including overlay and camera permissions and accessibility guidance for global interaction. Tracking must not start while a required tracking permission is missing. |
| Tracking is active, calibration is complete, and valid gaze output is available. | The user's face and eyes remain visible to the front camera. | NoTouch displays a gaze cursor and updates its position using the estimated gaze coordinates. |
| The user wants to calibrate. | The user attempts to start calibration. | Tracking must be running and fresh underlying eye features must be available. Missing, stale or invalid eye features must not enable collection. |
| Tracking is running and the user's eyes are visible. | The user follows the nine calibration targets. | NoTouch collects valid open-eye samples after each target is displayed and settling time has elapsed. Closed-eye, missing and invalid samples must not falsely complete a target. |
| Collection for all nine targets has completed. | The user reviews the result. | NoTouch displays the calibration report and offers single-target remeasurement or a full restart. Applying the candidate requires an explicit user action and an available model. |
| A candidate calibration model is available. | The user selects the action to use it. | NoTouch applies the model to the current process state and opens the tutorial, except when returning to the recovery flow. |
| A previous calibration exists in memory. | Recalibration is rejected, cancelled or interrupted. | NoTouch retains the previous in-memory model, exits the unsuccessful collection and does not report a successful replacement. A delayed result from an older collection must not overwrite the current model. |
| Live eye-detection status changes. | The home screen updates its guidance and button availability. | The layout remains stable and the user can understand why calibration is available or unavailable. |
| Calibration has been applied. | The user follows the tutorial. | The tutorial explains and practices dwell clicking and the current four-direction edge-bar scrolling workflow. Completion and skipping must be distinguishable. |

**Scope and prerequisites**

Basic setup and calibration require Android API 26 or later, a front-facing camera, and overlay and camera permissions. Initial Android permission dialogs may require touch or assistance. The accessibility service must be enabled for clicking or scrolling in other applications.

Calibration fits a personal gaze mapping from MediaPipe features; it does not retrain the landmark model. Large changes in head position or distance can invalidate predictions and may require recalibration. Invalid gaze output must not advance gaze-based selection.

Completing calibration does not by itself establish pointing accuracy. Accuracy is evaluated separately in the [Testing Documentation](Testing-Documentation#3-ai-module-testing).

**Calibration persistence**

The earlier specification required saving and restoring a compatible calibration after restarting the app. The reviewed v76 application path applies the model in memory; persistent model restoration after process termination is not established by that implementation.

Cross-process calibration reuse remains a deferred requirement. Stored calibration reports are not equivalent to a reloadable calibration model. The current release must not promise that a model survives process termination.

**Tutorial follow-up**

Alpha feedback identified difficulty returning to the tutorial after leaving it, uncertainty about completion versus skipping, and difficulty activating the lower scrolling control. Tutorial re-entry and the affected completion paths require follow-up verification. They are not marked resolved solely because the tutorial is implemented.

### Calibration quality and diagnosis — Iteration 4 contribution

**Historical scope:** the following subsection preserves the Iteration 4 requirements for v29. Its five-target iTracker pipeline and numeric acceptance gates do not describe the current v76 MediaPipe calibration. Current calibration requirements follow in the next subsection.

**Owner:** Kim Gyulim. **Implementation scope:** `gaze-tracking-improvements`, v29 / `0b65352`. This contribution uses five targets and a session-local iTracker-to-screen mapping; it does not claim baseline integration or cross-session reuse. These criteria state intended behavior, not completed UAT results.

**User story**

> As a user operating my phone with gaze, I want calibration to identify unstable estimates and explain failure, so that I can retry instead of receiving an unreliable pointer without guidance.

| ID | Given | When | Then |
|---|---|---|---|
| CAL4-R1 | Tracking is active and valid eye input is available. | The user completes the pre-calibration face/iris measurement and follows five targets. | The app collects valid samples, fits a personal screen mapping and checks its quality before activation. Pretrained iTracker and MediaPipe weights are not trained by the user. |
| CAL4-R2 | A candidate mapping has been fitted. | Its quality is evaluated. | Acceptance requires maximum within-target mapped RMS jitter ≤ 0.08, temporal-holdout RMS target error ≤ 0.12 and P90 error ≤ 0.20 in normalized screen coordinates. A failed condition rejects the candidate. These are engineering gates, not proven small-button accuracy targets. |
| CAL4-R3 | Calibration is rejected, with or without a prior valid session mapping. | The app reports the outcome. | Failure is explained, the rejected mapping is not activated, and any previous valid session mapping is retained. Without a prior mapping, the app must not claim calibration success. |
| CAL4-R4 | The user reports unstable pointing. | The user starts the six-second fixed-target diagnostic. | The pointer and interaction actions are suppressed during collection; the report separates raw model output, mapped output when available, filtered output and timing. Running diagnostics does not automatically alter calibration. |
| CAL4-R5 | Calibration has failed and no mapping is available. | The user starts diagnostics. | Raw model output can still be inspected; unavailable mapped accuracy is not presented as measured. |
| CAL4-R6 | A diagnostic report is generated. | The user reviews or explicitly shares it. | Numeric reports are stored in app-private storage, contain no camera images and are not uploaded automatically. |

**Verification status:** implementation and automated checks are recorded in [Testing Documentation](Testing-Documentation#calibration-follow-up--iteration-4-v29). Physical-device acceptance and independent target accuracy for v29 remain pending. Calibration completion alone does not satisfy the goal of accurate gaze interaction.

### Calibration quality and review — Iteration 5

**User story**

> As a user operating my phone with gaze, I want to review calibration quality and repeat problematic measurements, so that I can improve the mapping before using gaze controls.

| ID | Given | When | Then |
|---|---|---|---|
| CAL5-R1 | Tracking is active and fresh eye features are available. | The user begins calibration. | NoTouch presents nine targets and collects valid samples without requiring a separate mandatory face-alignment procedure. |
| CAL5-R2 | Eye input is missing, closed or invalid. | A calibration target is being measured. | Invalid input does not advance the sample count as valid data or falsely complete calibration. |
| CAL5-R3 | Nine target measurements are available. | A candidate mapping is fitted. | NoTouch reports internal validation error using later samples at the measured targets. The report identifies the target with the largest mean validation error. |
| CAL5-R4 | The result review is displayed. | The user chooses to remeasure the indicated target. | NoTouch repeats that target and recomputes the review using the retained measurements for the other targets. |
| CAL5-R5 | The result review is displayed. | The user chooses to repeat all targets. | NoTouch starts a new nine-target collection. |
| CAL5-R6 | The report contains internal calibration errors. | The user or team interprets the report. | Internal fit and same-target validation are distinguished from independent pointing accuracy and task completion. |
| CAL5-R7 | Tracking briefly loses eye input. | Valid input returns. | Recovery must not silently redefine the user's intended gaze position as the screen centre or activate a control without a new valid selection. |

CAL5-R7 expresses the required user-visible behaviour motivated by alpha feedback. The reported centre-shift problem requires reproduction and device-level regression testing; its root cause and resolution are not established by the feedback alone.

### 👆 Clicking

**User story**

> As a person with limited hand or arm mobility, I want to open apps and move between screens, so that I can handle everyday phone tasks without touching the screen.

**Acceptance criteria**

The following criteria assume that gaze control is active, calibration is complete, valid tracking is available and no edge-scroll bar owns the interaction. Global interaction also requires the accessibility service.

| Given | When | Then |
|---|---|---|
| An intended button or control is visible. | The user maintains valid gaze on it for one continuous second. | NoTouch activates the intended control once without requiring physical touch. |
| A dwell selection is in progress. | The user continues looking at the control. | A progress indicator appears around the gaze cursor and shows progress towards activation. |
| A dwell selection has started but is incomplete. | The user looks away or gaze input becomes invalid. | The pending selection is cancelled. Returning to the control requires a new full dwell; previous progress is not carried forward. |
| A control has just been activated. | The user continues looking at the same selected control. | No additional activation occurs during the following two seconds. |
| A dwell selection is incomplete. | Eye input is lost and subsequently restored. | No click is produced by the interrupted dwell or merely by tracking recovery. A later selection requires a new full dwell. |
| Interaction controls are paused, even if camera tracking remains active. | The user looks at a control. | No click is issued while controls remain paused. |
| An edge-scroll bar owns the interaction. | The user continues looking at that bar. | No underlying content item is activated by dwell clicking. |

**Evaluation criteria**

The existing controlled clicking criterion remains at least 16 successful trials out of 20, with exactly one intended activation within five seconds and no additional activation during the two-second look-away period.

Brief-glance testing requires zero unintended activations across ten trials using a 0.5-second glance followed by a two-second look-away period.

These are acceptance targets, not achieved results for v76. Cycle 2 UAT and alpha feedback show that reliable target selection remains a priority, particularly for small or closely spaced controls.

### ↕️ Scrolling

**User story**

> As a person with limited hand or arm mobility, I want to scroll using my gaze, so that I can handle everyday phone tasks without touching the screen.

**Acceptance criteria**

The following criteria assume that calibration is complete, tracking and interaction controls are active, and the accessibility service is enabled. Directional checks require content that supports scrolling in the tested direction.

| Given | When | Then |
|---|---|---|
| Scrollable content is visible. | The user maintains valid gaze on the upper, lower, left or right edge-scroll bar. | NoTouch scrolls in the corresponding supported direction after the bar's activation dwell. A wink is not required. |
| A scroll bar is being activated. | The user continues looking at it. | The interface displays direction and activation progress. |
| An edge-scroll bar owns the interaction. | Scrolling is pending or active. | Underlying content is not activated by gaze clicking. |
| Scrolling is active. | The user looks away from the edge bars towards the centre. | No new scroll gesture is issued from the previous bar dwell. |
| The user blinks normally. | No valid sustained edge-bar gaze is present. | Blinking alone does not enable scrolling or dispatch a scroll gesture. |
| Eye input is lost or stale. | A scroll action is pending. | Pending bar progress is reset and no new scroll action is issued from invalid input. |
| Eye input returns after loss. | The user looks at a scroll bar again. | A fresh valid bar dwell is required before a new scroll gesture. |
| The bottom navigation area is visible. | The user looks at the lower scroll bar. | The lower bar is positioned above the system navigation area to reduce conflict with navigation controls. |

**Change from the earlier specification**

The earlier wink-toggle workflow is superseded in the reviewed v76 service and tutorial by four-direction edge bars. Historical UAT cases that require a wink must retain their original wording and results, while new executions use a separately versioned edge-bar procedure.

Content scrolling and system navigation gestures are evaluated separately. Success on a scrollable page does not establish compatibility with notification-shade gestures, launcher gestures or every third-party application.

### ⌨️ Text-entry

**User story**

> As a person with limited hand or arm mobility, I want to type a short message using a gaze-controlled keyboard, so that I can communicate without touching the screen.

**Acceptance criteria**

The current implementation uses the external application's editor and keyboard, with a NoTouch panel for predictions and frequently used phrases. Each check starts from its specified field, draft and input state.

| Given | When | Then |
|---|---|---|
| An eligible field in KakaoTalk, Samsung Messages or Google Messages is focused and the keyboard is visible. | NoTouch detects the field. | The assistance panel opens automatically unless the user has closed it for the current field. |
| An eligible field in another application is focused and the keyboard is visible. | The user selects `AI 텍스팅 열기`. | The assistance panel opens for that field. |
| A password field is focused. | NoTouch checks whether writing assistance is available. | NoTouch does not offer AI text assistance for that field. |
| A message field is active and the frequent-phrase tab is open. | The user gaze-selects a phrase and continues looking at it. | The phrase is inserted once at the end of the current selection without deleting selected text or being inserted repeatedly. |
| The external application's keyboard is visible. | The user composes the prepared message using gaze. | The intended message is entered correctly without physical typing. |
| A draft is present and the cursor is at its end. | The user deletes and replaces the intended part using gaze controls. | Only the intended text changes. For example, changing `내일 오후 3시` to `내일 오후 4시` preserves the earlier text. |
| AI continuation candidates are visible for a prepared draft and include the intended continuation. | The user selects that continuation. | The draft becomes the intended completed message. |
| A candidate refers to an earlier input version or incompatible text range. | The user attempts to apply it. | NoTouch rejects the outdated candidate rather than applying it to changed text. |
| The frequent-phrase screen is open. | The user glances at an unintended phrase card for 0.5 seconds and then looks away for two seconds. | No phrase is inserted and the draft remains unchanged. |
| The editor, text or selection no longer matches the validated target. | An insertion is attempted. | NoTouch rejects the insertion rather than writing to an unverified target. |
| An insertion result cannot be fully confirmed. | NoTouch reports the result. | The user is asked to inspect the real editor. NoTouch does not automatically repeat the uncertain insertion. |
| The message is ready for review. | The user closes the assistance panel, reviews the draft and explicitly gaze-selects Send. | The message is sent exactly once and only after the explicit Send action. |
| AI prediction fails or the device is offline. | The user continues composing. | Existing editor text is not cleared and direct input through the application's keyboard remains available. |

**Scope and limitations**

The current panel provides `예측 후보`, `자주 쓰는 문장` and `닫기`. It does not provide the earlier separate NoTouch jamo keyboard or its independent draft-and-undo workflow.

KakaoTalk, Samsung Messages and Google Messages receive automatic panel opening. Other eligible editable fields use the explicit open button. This describes the discovery mechanism, not verified compatibility with every application or version.

Online prediction starts automatically while the panel is active and its prediction service is available. The current implementation does not provide the earlier separate in-app AI opt-in flow. Participants must be informed before testing that the active editor text used for predictions is sent to the prediction service.

All four alpha participants abandoned the combined message-composition task. Successful hands-free composition and sending therefore remain unmet at alpha-evidence level. Keyboard selection, candidate spacing and editing require follow-up verification.

### 🛟 Recover from Error

**User story**

> As a person with limited hand or arm mobility, I want clear guidance and recovery options when eye tracking stops, so that I can understand the problem and choose whether to troubleshoot or take a break.

**Acceptance criteria**

| Given | When | Then |
|---|---|---|
| Calibrated tracking and interaction controls are active in an eligible state. | Fresh camera observations indicate continuous face or eye recognition loss for approximately 20 seconds. | NoTouch displays help with `인식 문제 해결하기` and `잠시 쉬기`. |
| Camera results are delayed or absent. | No fresh observations are available. | NoTouch distinguishes a camera-result interruption from confirmed recognition loss. |
| The help card is visible. | The user selects `인식 문제 해결하기`. | NoTouch opens recovery guidance for the current problem and blocks background gaze actions during the transition. |
| The help card is visible. | The user selects `잠시 쉬기`. | Interaction controls pause and remain paused until an explicit resume action. |
| The help card is visible and controls have not been explicitly paused. | Valid tracking remains stable for two seconds. | The help card closes automatically. This differs from resuming explicitly paused controls. |
| Controls are paused. | The user selects `조작 재개` in the tracking notification or uses an available resume action. | Controls resume only when the required tracking conditions are available. |
| Camera tracking is active and fresh eye features are available. | The user explicitly selects recalibration. | Recalibration begins. Otherwise, its unavailable state is explained. |
| Recognition is lost during selection. | Tracking later returns. | Previous dwell progress is not reused and no delayed selection is issued. |
| No usable gaze is available. | The user needs to recover or stop. | Home and notification controls provide alternative access; touch or assistance may be required. |

**Follow-up from testing**

Cycle 2 feedback reported that automatic recovery occurred before the user could choose to rest. Alpha feedback also asked how to resume after taking a break.

The current implementation distinguishes automatic dismissal of the help card from explicit pause/resume. The clarity and timing of that distinction require user-level verification. Four successful alpha recovery scenarios do not establish that every recovery branch or pause/resume condition passed.

### 📊 Usage Data and Telemetry

**User story**

> As the project team, we want basic usage and reliability data linked to user stories, so that we can identify failed interactions and prioritize improvements during beta testing.

**Acceptance criteria**

| Given | When | Then |
|---|---|---|
| Telemetry is enabled. | A supported feature is requested. | NoTouch records feature usage with a stable feature label and build information. |
| An instrumented technical operation completes or fails. | Its result is available. | NoTouch records the operation, duration and result where supported. |
| Gaze processing is running. | Samples and aggregation windows become available. | NoTouch records tracking availability and technical latency without treating estimated positions as ground truth. |
| A supported crash or ANR occurs. | The reporting mechanism obtains and uploads the report. | Reliability evidence is attributed to the appropriate build and reporting period. |
| The user disables telemetry. | The setting is applied and the app is restarted. | The collection preference persists and the supported collection paths remain disabled. |
| No eligible data has been received. | A metric is reported. | Its value is marked unavailable or insufficient evidence rather than zero failures or successful operation. |
| Task completion is evaluated. | The team combines telemetry and participant observations. | Technical dispatch results remain separate from intended task completion, unintended actions and confirmed message delivery. |

# 6. Non-Functional Requirements

* Usability: Features shall be intuitive for users to use without high learning curve.
* Performance: The gaze cursor should respond to the user's gaze without noticeable delay.
* Reliability: The app should continue operating without crashing during a usage session, until it is stopped through the "stop" button.
* Privacy: Camera data should be processed on-device and should not be stored or shared without the user's consent.

* Offline setup and calibration: Basic tracking setup and personal calibration shall operate on-device without an LLM or network connection.

## 6.1 Iteration 5 Measurement and Evaluation

The following operational definitions supplement the requirements above. Targets are distinguished from achieved results.

| Requirement | Measurement and evaluation |
|---|---|
| Independent onboarding | The beta target is at least 80% of external testers completing setup within 15 minutes without live assistance. Report raw counts, assistance and failures. |
| Practical gaze control | The beta target is at least 80% successful selection trials and 80% successful scrolling trials without touch assistance, with an average of no more than one unintended action per five-minute control block. |
| Text-entry usability | The beta target is at least 80% of external testers completing both scripted messages within 12 minutes without touch assistance after entering the conversation. |
| Recovery | The beta target is at least 80% of external testers completing the recovery task within three minutes. Independent and assisted outcomes are reported separately. |
| Technical response time | Report mean and p95 by operation, outcome and build where event-level data is available. Include failed operations. Do not interpret HTTP duration as complete request-to-visible-result time. |
| Stability | Record crashes, ANR evidence and participant-observed interruptions. The beta target is at least 90% of started sessions reported crash-free. |
| ANR termination KPI | The observed target is below 1% ANR-terminated process sessions among uploaded eligible process sessions. Report numerator, denominator, build, reporting period and coverage limitations. This is distinct from Google Play's ANR rate. |
| Input safety | Invalid, stale or interrupted input must not trigger a delayed click, scroll, text insertion or automatic send. |
| Compatibility | Record device, Android version, keyboard, external application version and distributed APK for relevant tests. Unsupported or unverified combinations remain explicit. |

These beta targets follow the [Beta Testing Plan](Beta-Testing-Plan). They are not claimed as achieved by the supplied UAT or alpha results.

## 6.2 Privacy and Data Collection

Camera-based gaze estimation runs on the device. The current AI text-prediction path processes active editor text through the prediction relay and AI provider while the panel is active.

Custom telemetry includes technical events, timing, build/session information and estimated gaze coordinates. It must not be described as collecting no gaze information. The separate ANR session-upload endpoint sends session/build/timestamp and ANR-termination information rather than camera images or message contents.

Crashlytics may collect exception messages, stack traces and standard installation/session/device metadata. These SDK reports are included in the collection disclosure.

Telemetry is enabled by default in the reviewed implementation unless an earlier opt-out is saved. Users must be informed before testing about collection and the available disable setting. Disabling collection does not delete data already uploaded.

No API keys or telemetry report-read credentials may be included in the APK, public Wiki or submitted evidence.

# 7. User Interface Requirements

User interface was designed on Figma and can be accessed through the following [link](https://www.figma.com/design/JroNBA5ddd7cnJrVkefQN7/SWPP?node-id=13-4&t=bAX7UDSTvNGWA5NP-1). Following is the final user design interface currently applied in the application.

<img width=50% alt="Key Features" src="https://github.com/user-attachments/assets/1293be57-f642-4e6c-aa39-f725e1b540f6" />

## 🏠 Home Screen & Calibration Workflow

**Version scope:** this subsection describes the reviewed v76 nine-point calibration and result-review flow. Gyulim's v29 five-target iTracker implementation remains documented separately as historical work in [Design Documentation](Design-Documentation#327-calibration-and-gaze-accuracy--iteration-4).

The home screen displays three steps. **Start Camera** guides the user through overlay and camera permissions and starts front-camera tracking. Accessibility must be enabled separately for global clicking and scrolling. Initial system permission dialogs may require touch or assistance.

**Start Calibration** requires running tracking and fresh eye features. The calibration view presents nine targets, waits for settling and collects valid open-eye samples.

After collection, the result view displays internal validation errors and offers:

- `이 보정으로 시작` when a candidate model is available.
- Remeasurement of the indicated worst target.
- Remeasurement of all nine targets.

Applying an available model opens the clicking and scrolling tutorial, except when recalibration returns to the recovery flow. If recalibration is cancelled or fails, the previous in-memory model is retained. Persistent restoration after process termination is not promised by the current implementation.

The home status area should remain stable while live messages and button availability change.

## 👆 Clicking

When the user dwells on a point on the screen, a circular progress indicator appears around the gaze point and fills over the one-second dwell period. The click is triggered when the circle is complete.

<img width="672" height="433" alt="Gaze cursor change on dwell" src="https://github.com/user-attachments/assets/bd4d3534-126f-4d37-9b30-93d9d93fb3d6" />

## ↕️ Scrolling

Visible controls at the top, left and right screen edges and above the bottom navigation area support four-direction scrolling. The user looks at the corresponding bar to begin its activation dwell; a wink is not required.

Direction and progress feedback indicate the pending scroll. Looking towards the centre stops new bar-triggered scrolling. Invalid input clears pending progress, and content clicking is suppressed while a scroll bar owns the interaction.

The tutorial uses the same bar workflow and tracks actual movement in all four directions before reporting successful scroll practice.

## User assisting tool

**Historical feature scope:** the following describes the earlier Enlarge/Easy Control implementation. Its launcher and card-selection workflow are not established as integrated features of the reviewed v76 application and must not be presented as currently available without implementation and device evidence.

The Enlarge feature, labeled Easy Control (쉬운 조작) in the app, helps users select small or closely positioned controls when gaze movement makes ordinary dwell clicking difficult.

It presents nearby controls as large selectable cards. It does not magnify the entire screen or change the gaze estimation model.

## ⌨️ Text-entry

The Text-entry feature helps users compose messages through touch or gaze selection. The reviewed implementation uses the external application's own editor and keyboard, supplemented by AI candidates and frequently used phrases. Existing message content is preserved, and the user remains responsible for sending the message.

When an eligible field in KakaoTalk, Samsung Messages or Google Messages is focused and the keyboard is visible, the assistance panel opens automatically. After closing it, the user can reopen it using `AI 텍스팅 열기`.

Other eligible editable fields use the explicit `AI 텍스팅 열기` button. Password fields are excluded. This broader field discovery does not establish compatibility with every external application.

**Frequently used phrases**

The `자주 쓰는 문장` tab provides phrase cards that can be selected by touch or gaze. The current panel does not expose the earlier phrase-personalization screens.

**Direct typing**

Typing, deletion and cursor editing use the external application's keyboard and editor. The current panel does not replace the keyboard with a separate NoTouch jamo composer.

**AI suggestions**

The `예측 후보` tab displays available word completions and a sentence continuation. Suggestions require explicit selection before insertion. Prediction starts automatically while the panel is active and the service is available.

**Preserving content and handling failure**

NoTouch validates the bound editor, existing text and selection before writing. Failed or uncertain insertions are not repeated automatically. The real editor remains the place where the user reviews text and any uncertain outcome.

**Gaze interaction and exiting**

Panel controls support touch and one-second dwell selection. Panel selections must not also activate the underlying application. Outside the panel, the external keyboard remains available for gaze interaction.

`닫기` dismisses the panel and cancels its prediction activity. Closing the panel does not send the message.

## 🛟 Recovery and Pause

Recognition-loss help displays `인식 문제 해결하기` and `잠시 쉬기` after the eligible loss interval. The recovery screen explains the current problem and offers relevant actions.

If tracking becomes stable for two seconds before an explicit pause, the help card closes automatically. If the user selects `잠시 쉬기`, controls remain paused until an explicit resume action.

The ongoing tracking notification provides help, pause/resume and stop actions. Instructions must make the difference between automatic help dismissal and explicit pause/resume understandable.

## 👀 User Intent Prediction

AI-assisted text prediction is implemented in the current text-assistance panel. It proposes word completions and a continuation for the active editor text.

General user-intent prediction for arbitrary actions remains outside the verified current scope. Prediction usefulness, Korean fluency and successful hands-free message completion require separate evaluation; an implemented API path does not establish those outcomes.

# 8. Iteration 5 Implementation and Verification Status

The table below separates reviewed implementation from evidence in the supplied Cycle 2 UAT and alpha workbooks. The test APK versions were not recorded sufficiently to attribute every result to v76.

| Area | Reviewed implementation | Available testing evidence | Remaining work |
|---|---|---|---|
| Onboarding | Permission guidance, tracking startup and calibration availability checks are implemented. | Cycle 2: 13/13 onboarding checks marked Accepted. Alpha comments still request clearer permission instructions. | Verify independent setup on the distributed beta build and improve unclear guidance. |
| Calibration | Nine targets, result review, single-target retry and explicit application are implemented. | Cycle 2: 8/8 calibration checks marked Accepted. Accurate practical selection was still problematic. | Measure independent targets and distinguish calibration completion from pointing accuracy. |
| Tutorial | Dwell-click practice and four-direction edge-bar practice are implemented. | Alpha: 2/4 completed with difficulty and 2/4 abandoned. | Retest the lower bar, completion/skipping distinction and re-entry after leaving. |
| Clicking | Dwell selection, cancellation and repeated-selection prevention are implemented. | Cycle 2: 0/8 clicking checks marked Accepted. Alpha: 3/4 completed with difficulty and 1/4 abandoned. | Reproduce accuracy problems and repeat controlled selection and safety trials. |
| Scrolling | Four-direction edge bars are used by the service and tutorial. | Cycle 2: 1/6 checks marked Accepted under earlier scenario wording. Alpha: 3/4 completed, including 2 unaided. | Use a version-matched procedure and distinguish content scrolls from system gestures. |
| Text entry | Native-editor assistance, predictions and phrase insertion are implemented. | Cycle 2: 0/6 text-entry checks marked Accepted. Alpha: 0/4 completed the combined messaging task. | Prioritize reliable selection, input, editing, spacing and end-to-end message tasks. |
| Recovery | Recognition-loss help, recovery guidance and notification pause/resume are implemented. | Cycle 2: 7/9 checks marked Accepted. Alpha: 4/4 recovery scenarios completed unaided. | Verify automatic-dismiss timing, persistent pause and understandable resume instructions. |
| Telemetry | Analytics, crash reporting and the ANR session-upload path are present. | Implementation and earlier technical checks are documented separately; current device receipt and KPI results are not established by the supplied workbooks. | Verify event/report receipt on the distributed build and report actual counts and coverage. |

The 55 relevant Cycle 2 checks contain 33 Accepted and 22 Rejected entries after excluding the unrelated GPS example. These are recorded checklist verdicts, not a 60% task-completion or gaze-accuracy claim. Some rejected checks followed a reported inability to proceed because of inaccurate control.

Alpha testing contains four participants. All four abandoned the message-composition task. Successful recovery scenarios do not compensate for failure of that separate core user story.

Detailed results, limitations, changes and retest evidence belong in the [Testing Documentation](Testing-Documentation). Remaining fixes and verification tasks must also be reflected in the project schedule.