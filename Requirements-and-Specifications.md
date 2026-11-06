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
| Rev.3.0 | 2026.11.06 | Added Acceptance Criteria for Onboarding, |

# 2. Project Abstract
NoTouch is an Android prototype that explores hands-free smartphone interaction through gaze tracking. Designed for users who may have difficulty using touch controls, the system uses a smartphone’s front-facing RGB camera and MediaPipe facial and iris landmarks to estimate where the user is looking. After calibration, the estimated gaze position can control an on-screen pointer and support interactions such as dwell-based selection and gaze-based scrolling. The project focuses on making mobile interaction more accessible while addressing practical challenges such as pointer stability and changes in the user’s posture or distance from the device. The updated gaze pipeline is currently being integrated for testing. Evaluation will examine how reliably users can control the interface and help guide future improvements.

# 3. Customer
NoTouch is designed for people who have difficulty interacting with smartphones through touch, including people with limited hand mobility due to a disability, injury, or temporary condition. It may also help users whose hands are occupied and need a hands-free way to navigate their phones.

The initial target users are Android smartphone users who can use the front-facing camera and are comfortable looking at on-screen controls. NoTouch aims to make common interactions—such as selecting buttons and scrolling—more accessible through gaze.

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

THEN NoTouch will guide users to allow all required permissions.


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

### ⌨️ Type-entry
As a person with limited hand or arm mobility, 

I want to type a short message using a gaze-controlled keyboard, 

so that I can communicate without touching the screen. 

**_Acceptance Criteria_**


# 6. Non-Functional Requirements
* Usability: Features shall be intuitive for users to use without high learning curve.
* Performance: The gaze cursor should respond to the user's gaze without noticeable delay.
* Reliability: The app should continue operating without crashing during a usage session, until it is stopped through the "stop" button. 
* Privacy: Camera data should be processed on-device and should not be stored or shared without the user's consent.
# 7. User Interface Requirements
User interface was designed on Figma and can be accessed through the following [link](https://www.figma.com/design/JroNBA5ddd7cnJrVkefQN7/SWPP?node-id=13-4&t=bAX7UDSTvNGWA5NP-1).
## 🏠 Home Screen & Calibration Workflow
User starts in the home screen where three steps are displayed. First button is to start the camera, this includes asking for camera and accessibilities permission, second button is to start calibrating, in which the user will get instructions on calibration in the next screen before starting. If the user is doing calibration for the first time, then it would direct the user to a tutorial for clicking buttons and scrolling for onboarding. After it is finished, the user will be directed back to the home screen where the button to stop the app is now active and user is free to use the gaze point. 

<img width=70% alt="Screenshot 2026-10-23 010639" src="https://github.com/user-attachments/assets/14b12352-3a0a-46b5-bba2-0f0f91ce33a5" />

## 👆 Clicking
When the user dwells on a point on the screen, a circular progress indicator appears around the gaze point and fills over the one-second dwell period. The click is triggered when the circle is complete.

<img width="672" height="433" alt="Gaze cursor change on dwell" src="https://github.com/user-attachments/assets/bd4d3534-126f-4d37-9b30-93d9d93fb3d6" />

## ↕️ Scrolling
TBD — the decision or details haven’t been determined yet

## ⌨️ Text-entry
TBD — the decision or details haven’t been determined yet

## 👀 User Intent Prediction
In progress — currently being developed

