# Project: NoTouch
# AI Collaboration Report — Iteration 5

## Table of Contents

- [1. AI Usage](#1-ai-usage)
- [2. Prompt History, Results, Revisions and Fixes](#2-prompt-history-results-revisions-and-fixes)
- [3. Key Takeaways](#3-key-takeaways)

# 1. AI Usage

During Iteration 5, AI tools supported implementation, debugging, evaluation tooling and documentation:

- **Codex:** UI implementation, calibration and gaze projection support, and investigation of clicking and accessibility permissions.
- **Claude Code:** integration of gaze-evaluation tools with the home-screen candidate, logging and metric calculations, automated tests, data verification, plotting and report preparation.
- **ChatGPT:** evaluation planning, drafting prompts for Claude Code, and support with interpreting results and structuring documentation.

Team members selected the implementation to evaluate, reviewed proposed changes, performed the phone sessions and reviewed the resulting figures and report. Exact model versions were not recorded.

# 2. Prompt History, Results, Revisions and Fixes

| Member & Date | AI Agent/Model | Prompt | Result (Good / Error) | Prompt Revision (if any) | Manual Fixes & Reason |
|---|---|---|---|---|---|
|Josephine 11/30 | Codex | can you find out why i cannot click on navigation button n fix it | Changed but issue was not fixed | still cannot click on it, can you recheck bcs the first ever version of main can do it, maybe check it against that? | | 
| Josephine 11/30 | Codex | ok but now another problem arises, because scrolling is located at the bottom, it's hard to click on navigation button, propose a solution to fix this; try implementing that | Good | | 
| Josephine 11/30 | Codex | can you scan what else AI added UI that should be changed accross the screens? give me what it is, file + line number but dont change anything | Good | | |
| 정윤선 11/25 | Codex | On the main branch, remove the gray description below the error recovery popup’s title, keeping the title and buttons unchanged. Give users time to choose by keeping the popup visible for 2 seconds after gaze tracking recovers before dismissing it automatically. | Good | | |
| 정윤선 11/29 | Claude | For now, what I want to fix is that for texting assistance feature, it enables users to pick whether they would like to turn on the AI prediction feautre or not, but I would just like to make it turned on as a default, and just remove the turn off/on button , or those contract words. | Good | | |
| 정윤선 11/29 | Claude | Make AI typing assistance available whenever a text input field is focused, not just in messaging apps. In non-messaging apps, show an “AI 텍스팅 열기” button so users can open it manually. Do not open the assistance panel automatically. | Good | | |
| 정윤선 11/29 | Claude | Keep the assistance panel opening automatically when users first enter a conversation in a messaging app. Do not show the “AI 텍스팅 열기” button initially. If users dismiss the panel with “닫기”, show the button in the upper-right corner so they can reopen it. Hide the button while the panel is open. | Good | | |


# 3. Key Takeaways

- 
