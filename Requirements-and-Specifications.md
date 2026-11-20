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
|---------|------|-----------------------------|
| Rev.1.0 | 2026.10.09 | Initial Version; User stories, Acceptance Criteria, Wireframe, Use Case |
| Rev.2.0 | 2026.10.23 | Wireframe -> UI, User Interview Questions Added, User Stories for Onboarding Added |
| Rev.3.0 | 2026.11.06 | Added onboarding and setup/calibration acceptance criteria; clarified permissions, recalibration, saved-model reuse and calibration workflow. |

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

### 🤗 Onboarding and Setup

As a first-time user,

I want the app to guide me through its key features when I open it for the first time,

so I can understand how to use it without confusion.

As a first-time user,

I want to setup the app easily,

so I can use the app without any issues.

**_Acceptance Criteria_**

GIVEN I am a first-time user,

WHEN I finish calibration for the first time,

THEN the app guides me through its key features with an onboarding tutorial so I can understand how to use them

GIVEN NoTouch is open, camera permission is granted, and the user has completed calibration,

WHEN the user’s face and eyes are visible to the front camera,

THEN NoTouch displays a gaze cursor and updates its position based on the user’s estimated gaze.

GIVEN NoTouch is open and camera has not been started,

WHEN the user clicks on the first step "Start Camera",

THEN NoTouch guides the user through overlay and camera permissions required for tracking. Tracking must not start while a required tracking permission is missing.

GIVEN NoTouch is open,

WHEN the user starts calibration,

THEN tracking must be running and fresh underlying eye features must be available. Missing, stale or invalid eye features must not enable calibration. Invalid gaze output must not advance gaze-based selection.

GIVEN tracking is running and the user's eyes are visible,

WHEN the user follows the nine calibration targets,

THEN NoTouch collects valid open-eye samples at the target positions, allowing settling time and a blink break. Excessive face movement causes a retry of the affected collection.

GIVEN a new calibration has been accepted,

WHEN NoTouch activates the new model,

THEN it saves the calibration before replacing the previous active model and opens the tutorial.

GIVEN a previous calibration exists,

WHEN recalibration is rejected, cancelled or interrupted, or saving the new calibration fails,

THEN NoTouch keeps the previous model and saved calibration, exits the cancelled or failed collection, and does not report a successful replacement. A delayed result from an older collection must not overwrite the current model.

GIVEN a compatible calibration has been saved,

WHEN the user reopens NoTouch and restarts tracking,

THEN the saved calibration can be reused without requiring a new calibration solely because the app was restarted. The user can still choose to recalibrate when needed.

**Scope and prerequisites**

Basic setup and calibration require Android API 26 or later, a front-facing camera, and overlay and camera permissions. Initial Android permission dialogs may require touch or assistance. The accessibility service must be enabled separately for clicking or scrolling in other applications.

Calibration fits a personal gaze mapping from MediaPipe features; it does not retrain the landmark model. Large changes in head position or distance can invalidate predictions and may require recalibration. Completing calibration does not by itself establish pointing accuracy; accuracy is evaluated separately in the [Testing Documentation](Testing-Documentation#3-ai-module-testing).

### 👆 Clicking

As a person with limited hand or arm mobility,

I want to open apps, move between screens,

so that I can handle everyday phone tasks without touching the screen.

**_Acceptance Criteria_**

GIVEN gaze control is active, calibration is complete,

WHEN the user looks at a button and dwell on it for one continuous second,

THEN NoTouch "clicks" and run the highlighted button's function without requiring a physical touch.

GIVEN gaze control is active and calibration is complete

WHEN the user looks at a button

THEN a progress indicator should appear around the gaze dot, showing how much longer the user needs to dwell before the button is activated.

GIVEN gaze control is active, calibration is complete, and user is currently dwelling at a button

WHEN the user looks away from the button,

THEN the dwelling and clicking process will be cancelled and restarted.

### ↕️ Scrolling

As a person with limited hand or arm mobility,

I want to scroll using my gaze,

so that I can handle everyday phone tasks without touching the screen.

**_Acceptance Criteria_**

TBD — the decision or details haven’t been determined yet

### ⌨️ Text-entry

As a person with limited hand or arm mobility,

I want to type a short message using a gaze-controlled keyboard,

so that I can communicate without touching the screen.

**_Acceptance Criteria_**

# 6. Non-Functional Requirements

* Usability: Features shall be intuitive for users to use without high learning curve.
* Performance: The gaze cursor should respond to the user's gaze without noticeable delay.
* Reliability: The app should continue operating without crashing during a usage session, until it is stopped through the "stop" button.
* Privacy: Camera data should be processed on-device and should not be stored or shared without the user's consent.

* Offline setup and calibration: Basic tracking setup and personal calibration shall operate on-device without an LLM or network connection.

# 7. User Interface Requirements

User interface was designed on Figma and can be accessed through the following [link](https://www.figma.com/design/JroNBA5ddd7cnJrVkefQN7/SWPP?node-id=13-4&t=bAX7UDSTvNGWA5NP-1).

## 🏠 Home Screen & Calibration Workflow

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

TBD — the decision or details haven’t been determined yet

## 👀 User Intent Prediction

In progress — currently being developed