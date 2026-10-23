# Project: NoTouch
## Table of Contents
* [AI Usage](AI-Collaboration-Report-—-Iteration-2#1-ai-usage)
* [Prompt History, Results, Revision, Fixes](AI-Collaboration-Report-—-Iteration-2#2-prompt-history-results-revision-fixes)
* [Takeaways](AI-Collaboration-Report-—-Iteration-2#3-takeaways)
# 1. AI Usage
* UI Implementation: Codex
* Calibration and Gaze Projection: Codex
# 2. Prompt History, Results, Revision, Fixes
| Member & Date | AI Agent/Model | Prompt | Result (Good/ Error) | Prompt Revision (if any) | Manual Fixes & Reason |
|---|---|---|---|---|---| 
| Josephine [10.19] | Codex | <screenshot of the home screen UI attached> This is the UI of the home screen. Change the UI of the current home to this one. The font and color specifications is the following: All font family: Geologica Logo: --extra bold Steps header: --bold steps description: --medium steps numbers: --black text colors: #111246 steps numbers color: #E6E6FD button color: #066CEC button text color: #FFFFFF button (disabled state): #999EA5 | followed the give ui image, but text and responsiveness to screen was not fully rendered | why are you not following the font boldness guide i gave you. and can you make the size responsive so that everything is fit into one screen without the need for scrolling despite of the screen size? are the elements center-aligned? the boldness level is still not included, check it again against the following rules: Logo (NoTouch text): --extra bold Steps header: --bold steps description: --medium steps numbers: --black | - |
| Josephine [10.19] | Codex | can you check that im in the gaze-dwell-click branch right now, if yes, then i need to implement the clicking feature that if im dwelling on the button for 1 second then click it | The AI hallucinated on how the one-second button progress indicator should work since it was not specified in the initial prompt. However, its implementation matched the design, so the result was acceptable. | - | - |
| 김규림 [10.19] | Codex | I want to focus on how accurately the gaze point stays fixed. Left-right movement is not working well, and requiring calibration every time the app starts is inconvenient. Can we combine MediaPipe with head-movement recognition and distance estimation to correct the gaze position? Use that approach for the implementation | Implemented — iris, head-pose and distance features feed local gaze mapping. The pipeline handles invalid/stale results; the full suite passed 41 tests. Improvement in real-world gaze accuracy is not yet measured. | We do not have an IR camera yet. Use the phone's front camera as the current input. | - |
| 김규림 [10.19] | Codex | I want AI-based correction using data collected during development: keep the user's position fixed and have them look at the location they touch on the screen. Use those touch locations as training labels. I mean training during development, not asking users to do this after release. How can MediaPipe and distance information be combined with this? | Implemented — touch-labelled feature collection and local ridge regression. Training holds out the last session and compares models with/without distance. Real user data is still needed. | Not after release — I mean collecting the training data during development. | - |
| 김규림 [10.19] | Codex | We also need clicking, scrolling and typing. For clicking, closing the eyes for 1 second should enter a pending-click state; closing them for another 1 second should confirm the click. Scroll when the gaze goes sufficiently above or below the screen. Start typing after two quick blinks; for now, typing should use speech transcription. Later, we can consider gaze typing with autocomplete. | Implemented — long-blink arm/confirm, vertical dwell scrolling and double-blink voice triggering. Interaction-state tests passed; physical-phone behavior remains to be verified. | The eye gestures should trigger the actions; separate buttons should not replace these interaction rules. | - |
| 정윤선 [10.19] | Codex | | Good | - | - |
| 정윤선 [10.23] | Codex | | | | | 
# Key Takeaways
* AI worked best for small, clearly defined tasks.
* Specific instructions—such as screen layout, colors, fonts, and dwell time—helped it produce a useful starting point quickly.
* The quality of the output depended on the clarity of the instructions.
* Vague prompts often produced results that didn’t fit our design or project needs.
* Humans still need to define the requirements, design guidelines, and expected behavior.