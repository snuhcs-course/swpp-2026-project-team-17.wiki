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
* [3.2.2 Design Patterns](Design-Documentation#33-design-patterns)

# 1. Document Revision History
| Version | Date | Description |
|---------|------|-----------------------------|
| Rev.1.0 | 2026.10.09 | Initial Version; Related research on calibration pipeline design|
| Rev.2.0 | 2026.10.23 | Branch descriptions, high-level architecture, pipeline, tech-stack added|

# 2. Branch Description
Since the last iteration, branches were created for developing features and front-end. No merging has yet been done because all branches are still under development/ just finished development. Merging will be done starting in the next iteration. Current branches and states are as follow:
| Branch | Main Contents | Gaze Dwell-Click | Scrolling | App Tutorial |
|---|---|:---:|:---:|:---:|
| `main` | Initial baseline UI, camera setup, and calibration | ❌ | ❌ | ❌ |
| `feature/home-screen` | Refined home screen based on the Figma design; app tutorial; baseline camera setup and calibration | ❌ | ❌ | ✅ |
| `feature/gaze-dwell-click` | Refined home screen, baseline camera setup and calibration, and gaze dwell-click | ✅ | ❌ | ❌ |
| `home-gaze-integration` | Integrate the whole end-to-end pipeline, add more features including advanced scrolling, re-calibratration | ✅ | ✅ | ✅ |
| `gazecapture-experiment` | An experimental gaze-estimation branch integrating the pretrained GazeCapture iTracker model into the existing home screen, nine-point calibration, and tutorial flow.  | only in tutorial | ❌ | ✅ |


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

## 3.3 Design Patterns
Not available yet—will be added in Iteration 5 as instructed
