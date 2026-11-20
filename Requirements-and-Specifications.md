# NoTouch

## Table of Contents

* [Document Revision History](Requirements-and-Specifications#1-document-revision-history)
* [Project Abstract](Requirements-and-Specifications#2-project-abstract)
* [Customer](Requirements-and-Specifications#3-customer)
* [Competitive Landscape](Requirements-and-Specifications#4-competitive-landscape)
* [Functional Requirements](Requirements-and-Specifications#5-functional-requirements)
* [Non-Functional Requirements](Requirements-and-Specifications#6-non-functional-requirements)
* [User Interface Requirements](Requirements-and-Specifications#7-user-interface-requirements)

# 1. Document Revision History

| Version | Date | Description |
|---------|------|-------------|
| Rev.1.0 | 2026.10.09 | Initial Version; User stories, Acceptance Criteria, Wireframe, Use Case |
| Rev.2.0 | 2026.10.23 | Wireframe -> UI, User Interview Questions Added, User Stories for Onboarding Added |
| Rev.3.0 | 2026.11.06 | Added onboarding and setup/calibration acceptance criteria; clarified permissions, recalibration, saved-model reuse and calibration workflow. |
| Rev.4.0 | 2026.11.20 | Added target-user interview findings to Customer; structured and clarified acceptance criteria for onboarding, clicking, scrolling and text entry; documented scroll-mode behaviour and the Easy Control UI. |

| Rev.4.1 | 2026.11.20 | Added Gyulim's branch-scoped calibration quality, failure feedback and diagnostic requirements; distinguished v29 from the nine-point baseline. |

# 2. Project Abstract

NoTouch is an Android prototype that explores hands-free smartphone interaction through gaze tracking. Designed for users who may have difficulty using touch controls, the system uses a smartphone’s front-facing RGB camera and MediaPipe facial and iris landmarks to estimate where the user is looking. After calibration, the estimated gaze position can control an on-screen pointer and support interactions such as dwell-based selection and gaze-based scrolling. The project focuses on making mobile interaction more accessible while addressing practical challenges such as pointer stability and changes in the user’s posture or distance from the device. The updated gaze pipeline is currently being integrated for testing. Evaluation will examine how reliably users can control the interface and help guide future improvements.

# 3. Customer

NoTouch is designed for people who have difficulty interacting with smartphones through touch, including people with limited hand mobility due to a disability, injury, or temporary condition. It may also help users whose hands are occupied and need a hands-free way to navigate their phones.

The initial target users are Android smartphone users who can use the front-facing camera and are comfortable looking at on-screen controls. NoTouch aims to make common interactions—such as selecting buttons and scrolling—more accessible through gaze.

In an interview, a participant with limited hand mobility described using her knuckles to tap, but experiencing fatigue during prolonged use. Limited reach and positioning constraints sometimes require assistance from others. She found voice assistants useful for basic tasks, but reported unreliable recognition during more complex interactions and app navigation. Sensitive tasks, including password entry, often still required manual input.

These findings support prioritizing reliable hands-free interaction that reduces physical effort and the need to repeatedly reach for the phone. They also identify safe, private entry of sensitive information as a user need to address in the text-entry requirements. The broader goal is to help users complete everyday smartphone tasks more independently and with less reliance on external assistance.

# 4. Competitive Landscape

| Features | No Touch | Apple Gaze Tracker | Siri | Others |
|----------|:--------:|:------------------:|:----:|:------:|
| In-app interaction | O | O | X | O |
| User-intent prediction | O | X | X | X |

# 5. Functional Requirements

## 5.1 User Stories

The following user stories and acceptance criteria define the intended behaviour of NoTouch. Test results, unresolved issues and implementation limitations are recorded in the [Testing Documentation](Testing-Documentation#4-acceptance-testing).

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
| Tracking is running and the user's eyes are visible. | The user follows the nine calibration targets. | NoTouch collects valid open-eye samples at the target positions, allowing settling time and a blink break. Closed-eye samples are excluded. Excessive face movement causes a retry of the affected collection. |
| A new calibration has been accepted. | NoTouch activates the new model. | The calibration is saved before the previous active model is replaced, and the tutorial opens to guide the user through the interaction features. |
| A previous calibration exists. | Recalibration is rejected, cancelled or interrupted, or saving the new calibration fails. | NoTouch retains the previous model and saved calibration, exits the unsuccessful collection and does not report a successful replacement. A delayed result from an older collection must not overwrite the current model. |
| A compatible calibration has been saved. | The user reopens NoTouch and restarts tracking. | The saved calibration can be reused without requiring a new calibration solely because the app was restarted. The user can still choose to recalibrate. |

**Scope and prerequisites**

Basic setup and calibration require Android API 26 or later, a front-facing camera, and overlay and camera permissions. Initial Android permission dialogs may require touch or assistance. The accessibility service must be enabled for clicking or scrolling in other applications.

Calibration fits a personal gaze mapping from MediaPipe features; it does not retrain the landmark model. Large changes in head position or distance can invalidate predictions and may require recalibration. Invalid gaze output must not advance gaze-based selection.

Completing calibration does not by itself establish pointing accuracy. Accuracy is evaluated separately in the [Testing Documentation](Testing-Documentation#3-ai-module-testing).

### Calibration quality and diagnosis — Iteration 4 contribution

**Owner:** Kim Gyulim. **Implementation scope:** `gaze-tracking-improvements`, v29 / `0b65352`. The preceding nine-point and saved-model criteria describe the team baseline. This contribution uses five targets and a session-local iTracker-to-screen mapping; it does not claim baseline integration or cross-session reuse. These criteria state intended behavior, not completed UAT results.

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

### 👆 Clicking

**User story**

> As a person with limited hand or arm mobility, I want to open apps and move between screens, so that I can handle everyday phone tasks without touching the screen.

**Acceptance criteria**

The following criteria assume that gaze control is active, calibration is complete, valid tracking is available and scroll mode is OFF. Global interaction also requires the accessibility service.

| Given | When | Then |
|---|---|---|
| An intended button or control is visible. | The user maintains valid gaze on it for one continuous second. | NoTouch activates the intended control once without requiring physical touch. |
| A dwell selection is in progress. | The user continues looking at the control. | A progress indicator appears around the gaze cursor and shows progress towards activation. |
| A dwell selection has started but is incomplete. | The user looks away or gaze input becomes invalid. | The pending selection is cancelled. Returning to the control requires a new full dwell; previous progress is not carried forward. |
| A control has just been activated. | The user continues looking at the same selected control. | No additional activation occurs during the following two seconds. |
| A dwell selection is incomplete. | Eye input is lost and subsequently restored. | No click is produced by the interrupted dwell or merely by tracking recovery. A later selection requires a new full dwell. |
| Interaction controls are paused, even if camera tracking remains active. | The user looks at a control. | No click is issued while controls remain paused. |

### ↕️ Scrolling

**User story**

> As a person with limited hand or arm mobility, I want to scroll using my gaze, so that I can handle everyday phone tasks without touching the screen.

**Acceptance criteria**

The following criteria assume that calibration is complete, tracking and interaction controls are active, and the accessibility service is enabled. Directional checks require content that supports scrolling in the tested direction.

| Given | When | Then |
|---|---|---|
| Scroll mode is OFF. | The user performs a deliberate wink. | Scroll mode turns ON, and the cursor changes from red to blue to indicate the active mode. |
| Scroll mode is ON and scrollable content is visible. | The user looks towards the upper, lower, left or right scrolling region. | The content scrolls in the intended supported direction. Gaze interaction does not activate content items while scrolling. |
| Scroll mode is ON. | The user performs another deliberate wink. | Scroll mode turns OFF and the cursor returns to red. No new scroll action is issued in response to gaze position while the mode is OFF. |
| Scroll mode is OFF. | The user blinks normally or looks towards a scrolling region without deliberately enabling the mode. | Ordinary bilateral blinking and gaze position alone do not enable scroll mode or initiate scrolling. |
| Scroll mode is ON. | Eye input is lost and subsequently restored. | No new scroll action is issued while input is unavailable. Restoring tracking does not automatically re-enable scrolling; another deliberate wink is required. |

### ⌨️ Text-entry

**User story**

> As a person with limited hand or arm mobility, I want to type a short message using a gaze-controlled keyboard, so that I can communicate without touching the screen.

**Acceptance criteria**

These criteria follow the text-entry scenarios recorded in the UAT workbook. Each check starts from its specified field, draft and input state.

| Given | When | Then |
|---|---|---|
| A message field is active and the frequent-phrase screen is open. | The user gaze-selects a phrase and continues looking at it. | The phrase is appended once without replacing existing text or being inserted repeatedly. |
| The writing options and keyboard are visible. | The user selects direct input (`직접 입력하기`) and composes the prepared message using gaze. | The intended message is entered correctly without physical typing. |
| A draft is present and the cursor is at its end. | The user deletes and replaces the intended part using gaze controls. | Only the intended text changes. For example, changing `내일 오후 3시` to `내일 오후 4시` preserves the earlier text. |
| AI continuation candidates are visible for a prepared draft and include the intended continuation. | The user selects that continuation. | The draft becomes the intended completed message. |
| The frequent-phrase screen is open. | The user glances at an unintended phrase card for 0.5 seconds and then looks away for two seconds. | No phrase is inserted and the draft remains unchanged. |
| The message is ready for review. | The user exits NoTouch writing mode, reviews the draft and explicitly gaze-selects Send. | The message is sent exactly once and only after the explicit Send action. |


# 6. Non-Functional Requirements

* Usability: Features shall be intuitive for users to use without high learning curve.
* Performance: The gaze cursor should respond to the user's gaze without noticeable delay.
* Reliability: The app should continue operating without crashing during a usage session, until it is stopped through the "stop" button.
* Privacy: Camera data should be processed on-device and should not be stored or shared without the user's consent.

* Offline setup and calibration: Basic tracking setup and personal calibration shall operate on-device without an LLM or network connection.

# 7. User Interface Requirements

User interface was designed on Figma and can be accessed through the following [link](https://www.figma.com/design/JroNBA5ddd7cnJrVkefQN7/SWPP?node-id=13-4&t=bAX7UDSTvNGWA5NP-1).

## 🏠 Home Screen & Calibration Workflow

**Version scope:** the nine-point workflow and saved-model reuse below describe the baseline. Gyulim's v29 branch instead uses face/iris measurement followed by five targets, explicit calibration-quality failure feedback and an optional six-second fixed-target diagnostic. Its mapping is session-local. See [Design Documentation](Design-Documentation#327-calibration-and-gaze-accuracy--iteration-4).

The home screen displays three steps. **Start Camera** guides the user through overlay and camera permissions and starts front-camera tracking. Accessibility must be enabled separately for global clicking and scrolling. Initial system permission dialogs may require touch or assistance.

**Start Calibration** requires running tracking and fresh eye features. The next screen gives instructions and presents nine calibration targets, with settling time, a blink break and retries when excessive face movement affects collection.

Successful calibration is saved before the new model becomes active and opens the tutorial for clicking and scrolling. After the tutorial, the user returns to the home screen, where the stop control is available. If recalibration is cancelled or fails, the previous model is retained. A compatible saved calibration can be reused after restarting the app and tracking.

<img width=70% alt="Screenshot 2026-10-23 010639" src="https://github.com/user-attachments/assets/14b12352-3a0a-46b5-bba2-0f0f91ce33a5" />

## 👆 Clicking

When the user dwells on a point on the screen, a circular progress indicator appears around the gaze point and fills over the one-second dwell period. The click is triggered when the circle is complete.

<img width="672" height="433" alt="Gaze cursor change on dwell" src="https://github.com/user-attachments/assets/bd4d3534-126f-4d37-9b30-93d9d93fb3d6" />

## ↕️ Scrolling

When the user winks either eye, scroll mode is activated and the gaze cursor turns blue. Looking at the top, bottom, left, or right third of the screen scrolls in that direction, while looking at the center pauses scrolling. Winking again exits scroll mode and returns the cursor to red.

## User assisting tool
The Enlarge feature, labeled Easy Control (쉬운 조작) in the app, helps users select small or closely positioned controls when gaze movement makes ordinary dwell clicking difficult.

It presents nearby controls as large selectable cards. It does not magnify the entire screen or change the gaze estimation model.

## ⌨️ Text-entry
The Text-entry feature helps users compose messages through touch or gaze selection. It provides two writing methods: choosing a frequently used phrase and typing Korean text directly, with optional AI suggestions. Existing message content is preserved, and the user remains responsible for sending the message.

When an eligible message input field is focused, a Write with NoTouch (NoTouch로 작성) button appears. The writing interface opens only after the user selects this button. Search fields, password fields, and input fields that cannot be identified are excluded.

The current implementation includes input-field adapters for KakaoTalk, Samsung Messages, and Google Messages. An adapter must identify the expected message field and conversation header before offering text entry. Compatibility with individual app versions still requires device testing.

**Frequently used phrases**
 Six customizable Korean phrases appear in a fixed 2×3 layout. Saved changes persist between sessions.

**Direct typing**
 Large jamo buttons support Korean composition, deletion, spacing, and undo. Drafts are applied through Add to input field.

**Optional AI suggestions**
 Up to two word completions and one sentence continuation are available through an optional AI connection. Suggestions require explicit selection.

**Preserving content and handling failure**
  NoTouch validates the target field and preserves selected text. Failed or uncertain insertions retain the draft without automatic reinsertion.

**Gaze interaction and exiting**
 Controls support touch and one-second dwell selection while blocking background gaze actions. Turn off NoTouch writing closes the interface and preserves the draft.

## 👀 User Intent Prediction

In progress — currently being developed