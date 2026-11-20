# Project: NoTouch
# AI Collaboration Report — Iteration 4

## Table of Contents

- [1. AI Usage](#1-ai-usage)
- [2. Prompt History, Results, Revisions and Fixes](#2-prompt-history-results-revisions-and-fixes)
- [3. Key Takeaways](#3-key-takeaways)

# 1. AI Usage

During Iteration 4, AI tools supported implementation, debugging, evaluation tooling and documentation:

- **Codex:** UI implementation, calibration and gaze projection support, and investigation of clicking and accessibility permissions.
- **Claude Code:** integration of gaze-evaluation tools with the home-screen candidate, logging and metric calculations, automated tests, data verification, plotting and report preparation.
- **ChatGPT:** evaluation planning, drafting prompts for Claude Code, and support with interpreting results and structuring documentation.

Team members selected the implementation to evaluate, reviewed proposed changes, performed the phone sessions and reviewed the resulting figures and report. Exact model versions were not recorded.

# 2. Prompt History, Results, Revisions and Fixes

The entries below cover selected interactions. Anna's prompts are condensed summaries of related requests, rather than verbatim transcripts. Where no manual code fix was recorded, the final column describes the human review or decision.

| Member & Date | AI Agent/Model | Prompt | Result (Good / Error) | Prompt Revision (if any) | Manual Fixes & Reason |
|---|---|---|---|---|---|
| Josephine [11.10] | Codex | Add a retargeting feature where we add correction after calculating calibration accuracy/errors. while keeping the same UI design for consistency. do it after calibration is done before heading to tutorial. | Good | None | None |
| Anna [11.14–11.16] | Claude | Research alternative calibration methods for our smartphone gaze pipeline. Implement separate experimental candidates without changing the prediction pipeline, and adapt the existing evaluation tools to verify recordings, calculate metrics and generate figures and reports. | Good — prepared alternative calibration candidates and a reproducible evaluation workflow. The work supported exploration, rather than establishing an adopted accuracy improvement. | Follow-up prompts clarified the calibration procedures, restricted the scope of code changes and adapted the evaluation and plotting tools. | Conducted phone sessions and reviewed the figures and reports. The team selected a different calibration version, so these experimental results were kept separate from the documentation validating the selected version. |
| 정윤선 [11.13] | Codex | Inspect the Android code without editing, then report the files and implementation plan, including help access when overlays are unavailable. Wait for approval. Do not change branches or stage, commit, or push. Add clear tracking status messages and safe recovery: cancel gaze actions when input is lost, preserve blink/wink handling, and show a non-repeating help card after 20 seconds of confirmed detection loss. Offer troubleshooting through existing flows and manual pause/resume. Keep help accessible after the tutorial, support touch, and clean up timers and overlays on screen or lifecycle changes. Follow the existing style. Do not alter tracking algorithms, add dependencies or input methods, or change unrelated features. Separate automated checks from real-device validation. | Good | Needed more specified explanations on how I wanted this feature to be implemented. | None |
| 정윤선 [11.14] | Codex | Inspect the code and branch state without editing. Then propose the screens, keyboard reuse, external input sync, and files to change. Wait for approval and decisions on the supported messaging app and AI connection before implementing.Add a NoTouch composer for saved phrases or Korean jamo typing. Show it only for supported message fields, preserve existing text, and never send automatically. Provide the six specified Korean phrases in a 2×3 layout; allow edits that persist across restarts, with cancel preserving the original phrase. Typing should support Korean composition, delete, space, undo, and optional suggestions: up to two completions for the current word and one sentence continuation. Debounce requests, discard stale results, and preserve drafts on errors. Online predictions require opt-in and use only draft text.Before insertion, verify the app, field, and existing content. Append without overwriting; if verification or insertion fails, keep the draft in NoTouch. Provide a consistent way to turn off NoTouch and prevent gaze input from reaching background controls.Follow the existing white, navy, and blue style. Exclude emergency calls, conversation collection, automatic sending, and unrelated changes. Report automated checks separately from real-device validation. | Good | None | None |


# 3. Key Takeaways

- 
