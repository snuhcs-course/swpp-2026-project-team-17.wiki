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
| Rev.2.0 | 2026.10.23 | UI Added, User Interview Questions Added |

# 2. Project Abstract
NoTouch is an Android prototype that explores hands-free smartphone interaction through gaze tracking. Designed for users who may have difficulty using touch controls, the system uses a smartphone’s front-facing RGB camera and MediaPipe facial and iris landmarks to estimate where the user is looking. After calibration, the estimated gaze position can control an on-screen pointer and support interactions such as dwell-based selection and gaze-based scrolling. The project focuses on making mobile interaction more accessible while addressing practical challenges such as pointer stability and changes in the user’s posture or distance from the device. The updated gaze pipeline is currently being integrated for testing. Evaluation will examine how reliably users can control the interface and help guide future improvements.

# 3. Customer
NoTouch is designed for people who have difficulty interacting with smartphones through touch, including people with limited hand mobility due to a disability, injury, or temporary condition. It may also help users whose hands are occupied and need a hands-free way to navigate their phones.

The initial target users are Android smartphone users who can use the front-facing camera and are comfortable looking at on-screen controls. NoTouch aims to make common interactions—such as selecting buttons and scrolling—more accessible through gaze.

# 4. Competitive Landscape
| Features | No Touch | Apple Gaze Tracker | Siri | Others |
|----------|:--------:|:------------------:|:----:|:------:|
| In-app interaction | O | O | X | ? |
| User-intent prediction | O | X | X | X |

# 5. Functional Requirements
## 5.1 User Stories
# 6. Non-Functional Requirements
# 7. User Interface Requirements
User interface was designed on Figma and can be accessed through the following [link](https://www.figma.com/design/JroNBA5ddd7cnJrVkefQN7/SWPP?node-id=13-4&t=bAX7UDSTvNGWA5NP-1).
### App Home Screen & Calibration Workflow
<img width=70% alt="Screenshot 2026-10-23 010639" src="https://github.com/user-attachments/assets/14b12352-3a0a-46b5-bba2-0f0f91ce33a5" />
