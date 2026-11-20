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
|---------|------|-------------|
| Rev.1.0 | 2026.10.09 | Initial Version; Related research on calibration pipeline design |
| Rev.2.0 | 2026.10.23 | Branch descriptions, high-level architecture, pipeline, tech-stack added |
| Rev.3.0 | 2026.11.20 | Added retargeting design and algorithm analysis, including target sampling, global bias correction and application limits; improved formatting of the Enlarge and retargeting sections. |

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



## 3.3 Design Patterns
Not available yet—will be added in Iteration 5 as instructed


## Calibration contribution — Iteration 4

[Calibration and Gaze Accuracy — Iteration 4](Calibration-and-Gaze-Accuracy-Iteration-4) documents Gyulim's five-target iTracker branch (`gaze-tracking-improvements`, v29 / `0b65352`), calibration quality checks, diagnostic workflow, automated evidence and pending physical-device validation. This branch-specific update does not replace the baseline nine-point implementation or imply integration into main.
