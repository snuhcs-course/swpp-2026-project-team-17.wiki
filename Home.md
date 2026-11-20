# Welcome to the swpp-2026-project-team-17 wiki!

***

# Project: NoTouch

**Hands-free smartphone interaction through gaze tracking.**

NoTouch is an Android project that explores how users can navigate a smartphone without touching the screen. It uses the phone’s front camera to estimate gaze and move an on-screen pointer, with interaction methods such as dwell selection and gaze-based scrolling.

## Project overview

People who have limited hand mobility—or who need to keep their hands occupied—may find touch-based smartphone interaction difficult. NoTouch explores an alternative way to interact with a phone using gaze.

The project is being developed and tested for Android using a smartphone’s RGB front camera.

## How it works

The planned gaze pipeline follows these steps:

1. Capture frames from the front camera.
2. Detect facial and iris landmarks with MediaPipe.
3. Estimate head pose and face distance.
4. Predict a screen position from the extracted features.
5. Validate and smooth the prediction.
6. Move the pointer and support gaze-based interaction.

## Features

- **Gaze pointer:** Moves an on-screen pointer based on the estimated gaze position.
- **Dwell selection:** Selects an item after the user looks at it for a set amount of time.
- **Gaze-based scrolling:** Scrolls when the user looks toward a designated screen area.
- **Calibration:** Maps the user’s gaze to screen positions.
- **Blink confirmation:** Explores using a blink pattern as an additional input method.

> Feature availability may change as implementation and testing continue.

## Current progress

The updated gaze pipeline is being integrated. Testing and decisions about the next improvement strategy will follow once integration is complete.

## Team

| Member |
|---|
| 김규림 | 
| 정윤선 | 
| Josephine Elysia Linfred | 
| Anna Kozhemyakina |

## Calibration contribution — Iteration 4

[Calibration and Gaze Accuracy — Iteration 4](Calibration-and-Gaze-Accuracy-Iteration-4) documents Gyulim's five-target iTracker branch (`gaze-tracking-improvements`, v29 / `0b65352`), calibration quality checks, diagnostic workflow, automated evidence and pending physical-device validation. This branch-specific update does not replace the baseline nine-point implementation or imply integration into main.
