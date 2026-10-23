# Design Documentation
# Project: NoTouch
## Table of Contents
* [Document Revision History](Requirements-and-Specifications#1-document-revision-history)
* [System Design](Requirements-and-Specifications#2-project-abstract)
> * [System Architecture]()
> * [Design Details]()
> * [Design Patterns]()

# 1. Document Revision History
| Version | Date | Description |
|---------|------|-----------------------------|
| Rev.1.0 | 2026.10.09 | Initial Version; Related research on calibration pipeline design|
| Rev.2.0 | 2026.10.23 | Branch descriptions, designed pipeline,  |

# 2. Branch Description
Since the last iteration, branches were created for developing features and front-end. No merging has yet been done because all branches are still under development/ just finished development. Merging will be done starting in the next iteration. Current branches and states are as follow:
| Branch | Main Contents | Gaze Dwell-Click | Scrolling | App Tutorial |
|---|---|:---:|:---:|:---:|
| `main` | Initial baseline UI, camera setup, and calibration | ❌ | ❌ | ❌ |
| `feature/home-screen` | Refined home screen based on the Figma design; app tutorial; baseline camera setup and calibration | ❌ | ❌ | ✅ |
| `feature/gaze-dwell-click` | Refined home screen, baseline camera setup and calibration, and gaze dwell-click | ✅ | ❌ | ❌ |
| `feature/[branch-name]` | [Briefly describe the branch’s changes] | ❌ | ❌ | ❌ |
| 'home-gaze-integration' | [Integrate the whole end-to-end pipeline, add more features including advanced scrolling, re-calibrating | ✅ | ✅ | ✅ |

# 3. System Design
## 3.1 System Architecture
### 3.1.1 High-level Architecture
<img width="3648" height="352" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/db5e1c7d-4354-46f3-8d6e-3ef3d3daa97b" />

### 3.1.2 Technology Stack & Libraries
* **Platform:** Android
* **UI:** Native Android Views built with Kotlin
* **Camera:** CameraX
* **Face and eye landmarks:** MediaPipe Tasks Vision

## 3.2 Design Details
### 3.2.1 Gaze-dwell Algorithm
Implementation on progress.
<img width="520" height="240" alt="image" src="https://github.com/user-attachments/assets/eec10309-e82c-4b76-b272-9ac56311152a" />

## 3.3 Design Patterns
Not available yet—will be added in Iteration 5 as instructed