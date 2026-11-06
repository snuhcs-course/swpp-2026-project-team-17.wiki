# Project: NoTouch
# AI Collaboration Report — Iteration 3

## Table of Contents

- [1. AI Usage](#1-ai-usage)
- [2. Prompt History, Results, Revisions and Fixes](#2-prompt-history-results-revisions-and-fixes)
- [3. Key Takeaways](#3-key-takeaways)

# 1. AI Usage

During Iteration 3, AI tools supported implementation, debugging, evaluation tooling and documentation:

- **Codex:** UI implementation, calibration and gaze projection support, and investigation of clicking and accessibility permissions.
- **Claude Code:** integration of gaze-evaluation tools with the home-screen candidate, logging and metric calculations, automated tests, data verification, plotting and report preparation.
- **ChatGPT:** evaluation planning, drafting prompts for Claude Code, and support with interpreting results and structuring documentation.

Team members selected the implementation to evaluate, reviewed proposed changes, performed the phone sessions and reviewed the resulting figures and report. Exact model versions were not recorded.

# 2. Prompt History, Results, Revisions and Fixes

The entries below cover selected interactions. Anna's prompts are condensed summaries of related requests, rather than verbatim transcripts. Where no manual code fix was recorded, the final column describes the human review or decision.

| Member & Date | AI Agent/Model | Prompt | Result (Good / Error) | Prompt Revision (if any) | Manual Fixes & Reason |
|---|---|---|---|---|---|
| Josephine [11.05] | Codex | Check why clicking no longer works outside the app on `feature/home-screen`. Investigate permissions and compare the implementation with `feature/gaze-dwell-click`; restore the working clicking mechanism. | **Error:** identified a permissions problem but did not complete the requested fix and removed parts of the app. | Clarify the intended change before editing: Camera Start should guide the user through camera permission and enabling **NoTouch 눈 조작** in Android Accessibility settings. | Discarded the local AI changes and pulled the remote branch again to restore the previous implementation. |
| Anna [11.02] | Claude Code | Adapt the existing Iteration 3 gaze evaluation to the home-screen candidate. Preserve its prediction and calibration behaviour, prepare logging, metrics, tests and a structured report template, and stop before official data collection. | **Good:** prepared evaluation tools compatible with the candidate. Automated checks passed; the subsequent phone pilot confirmed collection, export, checksum verification and exact replay. | Changed the evaluation base from the main-based implementation to the home-screen candidate. Requested selective adaptation of the evaluation tools rather than merging the different gaze pipelines. | Anna chose the candidate after comparing behaviour on the phone, then performed the pilot and two complete sessions with fresh calibrations. These measurements required human participation. |
| Anna [11.02] | Claude Code | Implement two understandable figures per session: target versus mean estimated gaze, and mean target error for the two passes. Generate them from the verified ANNA recordings and keep the plotting process reproducible. | **Good:** produced four figures, each in SVG and PNG, with matching scales for comparison. Plotted values were checked against the analyzer outputs. | Explicitly select the completed S1 and S3 recordings by session ID, preserve their recorded labels, and exclude pilot and interrupted recordings from the figures. | Anna reviewed and approved all four figures for readability. The interrupted run was excluded with its reason documented and its original export retained. |
| Anna [11.02] | Claude Code | Complete the evaluation README with the purpose, implementation, metrics, session results, figure links, pass/fail analysis, limitations, future work and reproduction instructions. Base conclusions on the saved data. | **Good:** produced a report supported by numerical results and diagnostic tables. Both sessions were **NOT_MET**: only 2/32 and 1/32 presentations succeeded, while availability, sample rate, jitter and latency met their thresholds. | Requested concise analysis tied to specific numbers, with possible explanations distinguished from demonstrated findings and suggested improvements presented as future work. | Anna reviewed the figures and report and chose to publish the evaluation on a separate branch. The measured accuracy failures were retained in the report. |
|정윤선 [11.02] | Chat GPT | I’m working with `feature/home-screen` and `home-gaze-integration`. The integration branch uses the updated frontend and the gaze estimation pipeline from `codex/gpt54-gaze-context`, but its tracking performs worse than the simpler version in `feature/home-screen`. Replace only the underlying gaze estimation pipeline in `home-gaze-integration` with the naive implementation from `feature/home-screen`. Preserve the updated frontend and interaction features, including clicking and scrolling.Before editing, list the changes needed and what will remain unchanged. Wait for my approval before modifying code, and do not add tests. | Good | None | None |

The evaluation above concerns the home-screen candidate build `a8f08696afd3a550bd20c9d4c52fd657123fcdcb`. The report, data and plotting tools were saved on `feature/gaze-evaluation-home-screen-iter3`.

Supporting evidence: [Gaze Evaluation Report and linked artefacts](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/72411ec35d5d6e9547c322de3d7a14e65812b82e/docs/evaluation/iteration3/README.md).

# 3. Key Takeaways

- **Specify the branch and the scope of a change.** The evaluation initially targeted a different pipeline. Adapting the tools to the chosen candidate required explicit instructions to preserve its gaze and calibration behaviour.
- **Review AI changes before accepting them.** The clicking investigation identified a relevant issue but introduced unwanted changes. Restoring the previous implementation prevented those edits from being retained.
- **Separate software correctness from measured performance.** Passing tests, valid recordings and exact replay supported confidence in the evaluation process. The phone measurements still showed poor gaze accuracy.
- **Keep evaluation criteria fixed before collecting results.** Recording the protocol and thresholds beforehand allowed the report to retain unsuccessful outcomes without changing the definition of success.
- **Treat explanations as hypotheses until tested.** The figures showed systematic displacement and generally higher errors in the second pass. They did not establish the cause: elapsed time and presentation order changed together.
