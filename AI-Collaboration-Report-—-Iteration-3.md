# Project: NoTouch
## Table of Contents
* [AI Usage](AI-Collaboration-Report-—-Iteration-3#1-ai-usage)
* [Prompt History, Results, Revision, Fixes](AI-Collaboration-Report-—-Iteration-3#2-prompt-history-results-revision-fixes)
* [Takeaways](AI-Collaboration-Report-—-Iteration-3#3-takeaways)
# 1. AI Usage
* UI Implementation: Codex
* Calibration and Gaze Projection: Codex
# 2. Prompt History, Results, Revision, Fixes
| Member & Date | AI Agent/Model | Prompt | Result (Good/ Error) | Prompt Revision (if any) | Manual Fixes & Reason |
|---|---|---|---|---|---| 
| Josephine [11.05] | Codex | make sure that the current branch is home-screen, and then examine why clicking is not working outside of the app. i am suspicious from permissions so also check that among other examination. it worked before so you can also compare the current one to feature/gaze-dwell-click branch in remote if needed. then can you fix it so that feature/home-screen applies the same mechanism for clicking as the one in feature/gaze-dwell-click so that it works fine again outside-app | Bad Result; it confirms my suspicion of the problem but does not correct it and instead deleted some parts of the app. | confirm what to do before making changes, i need it so that when Camera Start is clicked as the first step, it does not only direct user to enable camera permission (current version), but also change the screen to enable NoTouch 눈 조작 in the android accesibility settings, so that after this step, all permission needed is all allowed | abort all local changes and re-pull the remote branch version |


# 3. Key Takeaways
