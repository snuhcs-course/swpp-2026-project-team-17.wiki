# Project: NoTouch
# AI Collaboration Report — Iteration 5

## Table of Contents

- [1. AI Usage](#1-ai-usage)
- [2. Prompt History, Results, Revisions and Fixes](#2-prompt-history-results-revisions-and-fixes)
- [3. Key Takeaways](#3-key-takeaways)

# 1. AI Usage

During Iteration 5, AI tools supported implementation, debugging, evaluation tooling and documentation:

- **Codex:** UI implementation, calibration and gaze projection support, and investigation of clicking and accessibility permissions.
- **Claude Code:** scrolling investigation and fixes, regression tests, integration of gaze-evaluation tools with the home-screen candidate, logging and metric calculations, data verification, plotting and report preparation.
- **ChatGPT:** evaluation planning, scrolling test scenarios, drafting prompts for Claude Code, and support with interpreting results and structuring documentation.

Team members selected the implementation to evaluate, reviewed proposed changes, performed the phone sessions and reviewed the resulting figures and report. Exact model versions were not recorded.

# 2. Prompt History, Results, Revisions and Fixes

Anna’s entries summarize related requests rather than reproduce verbatim transcripts.

Gyulim’s entries below are English summaries of actual requests and the supplied Beta task brief, not verbatim prompts. The implementation reference is the December 3 v77 build; this date does not imply that every underlying request was made that day.

| Member & Date | AI Agent/Model | Prompt | Result (Good / Error) | Prompt Revision (if any) | Manual Fixes & Reason |
|---|---|---|---|---|---|
| Josephine 11/30 | Codex | can you find out why i cannot click on navigation button n fix it | Changed but issue was not fixed | still cannot click on it, can you recheck bcs the first ever version of main can do it, maybe check it against that? | |
| Josephine 11/30 | Codex | ok but now another problem arises, because scrolling is located at the bottom, it's hard to click on navigation button, propose a solution to fix this; try implementing that | Good | | |
| Josephine 11/30 | Codex | can you scan what else AI added UI that should be changed accross the screens? give me what it is, file + line number but dont change anything | Good | | |
| 정윤선 11/25 | Codex | On the main branch, remove the gray description below the error recovery popup’s title, keeping the title and buttons unchanged. Give users time to choose by keeping the popup visible for 2 seconds after gaze tracking recovers before dismissing it automatically. | Good | | |
| 정윤선 11/29 | Claude | For now, what I want to fix is that for texting assistance feature, it enables users to pick whether they would like to turn on the AI prediction feautre or not, but I would just like to make it turned on as a default, and just remove the turn off/on button, or those contract words. | Good | | |
| 정윤선 11/29 | Claude | Make AI typing assistance available whenever a text input field is focused, not just in messaging apps. In non-messaging apps, show an “AI 텍스팅 열기” button so users can open it manually. Do not open the assistance panel automatically. | Good | | |
| 정윤선 11/29 | Claude | Keep the assistance panel opening automatically when users first enter a conversation in a messaging app. Do not show the “AI 텍스팅 열기” button initially. If users dismiss the panel with “닫기”, show the button in the upper-right corner so they can reopen it. Hide the button while the panel is open. | Good | | |
| Anna 11/23 | Claude | can you check why left/right scrolling doesn't switch between home-screen pages? up/down seems fine. try a small fix on a separate branch, but please leave the gaze pipeline and vertical scrolling alone. | Good — identified a short, slow horizontal swipe and implemented a longer, faster one. Vertical scrolling and gaze processing were preserved. | Keep the new parameters specific to horizontal gestures rather than changing the shared scrolling settings. | Reviewed the scope and kept the fix on a separate branch for testing. No manual code fix was recorded. |
| Anna 11/23 | Claude| can you add regression tests and suggest a few practical scrolling checks? let's cover launcher pages, a horizontal carousel, and normal up/down scrolling. also check that stopping or leaving scroll mode doesn't accidentally click anything. | Good — eight regression tests were added. On the emulator launcher, the old gesture changed pages in 0/6 attempts and the revised gesture in 6/6. | Check whether the page actually changes, not just whether Android accepts the gesture. Keep emulator results separate from phone testing. | Tried the revised APK on a phone and reported that it worked reasonably well. This was an initial check rather than a complete cross-app validation. |

| 김규림 — v77, 12/03 | Codex (exact model version not recorded) | Investigate why the pointer jumps after blinking and why a stable button selection keeps restarting. Distinguish calibration changes, filter recovery and target cancellation before changing the gaze mapping. | Good at code/test level — identified excessive catch-up in the first filtered sample after an input gap and unconditional dwell cancellation on accessibility content updates. Adjusted recovery timing and revalidated the target on updates. Calibration coefficients and sensitivity were preserved. | Keep the scope on calibration and common selection; preserve unrelated UI, text entry and system navigation. | Provided failure reports and constrained the scope. No manual source-code fix is claimed. Physical-device improvement has not yet been verified. |
| 김규림 — v77, 12/03 | Codex (exact model version not recorded) | Make button selection tolerate brief blinks and small departures, but cancel the old selection when the user looks at a different button. | Good at code/test level — short interruptions pause dwell without earning selection time; longer interruptions cancel it. A different target starts a new dwell, and changed target labels invalidate the previous selection. | Avoid retaining an old target long enough to click the wrong button. Keep ordinary scrolling and double-blink behavior covered by regression tests. | The supplied team task brief defined these safety boundaries. Real selection time and accidental-click rates still require before/after phone trials. |
| 김규림 — v77, 12/03 | Codex (exact model version not recorded) | Use the calibration-stability task brief to add preparation guidance, keep in-progress instructions short, and verify the change before providing an APK. | Good — added a preparation dialog, retained the existing screen when cancelled, and prepared consistent distance/glasses/lighting guidance. All 254 unit tests passed and the debug APK built successfully; versionCode and signing certificate were checked. | Keep the changes on a separate branch for team integration, and do not treat passing automated tests as proof of gaze accuracy. | v77 was uploaded for device testing. The 30–50 cm guidance is a recommended test setup, not a validated recognition threshold. No new phone results are claimed. |

Gyulim's implementation: [commit 4a407ce](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/4a407ce), branch `calibration-selection-stability`. The [verification notes and before/after test protocol](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/4a407ce/docs/beta-calibration-selection.md) distinguish automated checks from pending device trials. At the time of this report, this change had been pushed to the separate branch, not merged into main.

# 3. Key Takeaways

- Android accepting a scrolling gesture does not mean the intended page changed. Testing actual content movement helped identify a problem that successful dispatch callbacks alone would have missed.
- Keeping the horizontal fix separate from vertical scrolling and gaze processing made the change easier to review and compare. Emulator checks provided useful evidence, while phone testing was still needed to assess the complete interaction.
- Gyulim: Similar visible symptoms can come from different layers: a filter resuming after missing input, a changed calibration mapping, or a cancelled dwell timer. AI-assisted code inspection helped separate these causes without another broad sensitivity change.
- Gyulim: Preserving selection progress needs explicit limits. Missing input must not count toward dwell, and looking at a different or changed target must invalidate the old selection.
- Gyulim: Automated regression tests and a successful APK build establish specific software behavior, not real gaze accuracy. Blink recovery, selection time, accidental clicks and recalibration counts still need matched before/after phone tests.
