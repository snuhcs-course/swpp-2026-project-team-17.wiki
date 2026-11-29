# NoTouch — Beta Testing Plan

> Baseline: local `main` commit `72d93c7`, version `0.16.4-calibration` (version code 64).
> Telemetry update (November 29, 2026): Section 4 reflects `main` commit `f38f60a`, version `0.16.5-telemetry` (version code 65). The remaining test plan and proposed thresholds are unchanged; record the actual distributed build before testing.
>
> Recruitment numbers, dates, and success thresholds below are proposed targets, not completed testing results.

## 1. Scope and Objectives

NoTouch is an Android application supporting gaze-based interaction with other apps, including dwell selection, four-direction edge scrolling, and AI-assisted text entry.

This beta will evaluate whether users outside the development team can use these features on their own devices with written instructions and without live developer assistance. It extends alpha scenarios S1–S5 to independent use across devices and everyday environments.

The distributed APK’s version and source commit will be recorded before testing. Uncommitted local changes are excluded from the baseline.

| Objective | Importance and evidence | Success criteria |
| --- | --- | --- |
| **O1. Independent onboarding:** Can new users install NoTouch, grant permissions, calibrate, and complete the tutorial? | Setup is necessary before gaze interaction becomes usable. Collect outcomes, elapsed time, calibration retries, and assistance requests. | At least **80% of external testers** complete setup within **15 minutes**, without live assistance. |
| **O2. Practical gaze control:** Can users select targets and scroll in their intended directions? | Successful gesture dispatch alone does not establish useful control. Collect user-confirmed outcomes for predefined selection and scrolling trials. | At least **80% of selection trials** and **80% of scrolling trials** succeed without touch assistance; average unintended actions are no more than **one per five-minute control block**. |
| **O3. Useful AI-assisted messaging:** Can users compose and send two scripted messages using predictions and saved phrases? | Suggestions must preserve intended meaning and work with the actual messaging editor. Collect completion, time, usefulness ratings, and failures. | At least **80% of external testers** complete both messages within **12 minutes**, without touch assistance after entering the conversation. Predictions also meet Section 5 thresholds. |
| **O4. Stable operation and understandable recovery:** Can users complete a session and handle tracking interruption? | Recognition loss and device differences may prevent independent use. Collect crash reports and recovery outcomes. | At least **90% of started sessions** are reported crash-free, and at least **80% of external testers** complete recovery within **three minutes**. |

All percentages will be reported with raw counts. With five external testers, an 80% participant-level threshold requires at least four successes. These are exploratory acceptance targets; the sample cannot establish population-wide reliability.

## 2. Participants, Schedule, and Distribution

### 2.1 Participants

We will recruit **five out-of-class testers**, with a minimum target of three, through personal contacts and university communities outside the course.

They will be separate from the approximately **three assigned in-class testers**. Results from the two groups will be reported separately.

Participants should:

- Be unfamiliar with NoTouch’s implementation.
- Be able to read the Korean interface and scripted messaging prompts.
- Own an Android phone with a front-facing camera, Android 8.0/API 26 or later, and an ABI supported by the distributed APK.
- Be willing to enable camera, overlay, and accessibility permissions after reviewing their purpose.

We will aim for at least two phone models and variation in screen size, Android version, and glasses use. Relevant device characteristics and broad lighting conditions will be recorded without unnecessary personal information.

The intended users include people who benefit from hands-free interaction. If recruited testers do not represent users with motor impairments, this limitation will be stated explicitly. The beta will not establish accessibility effectiveness for that population.

### 2.2 Proposed Schedule

All dates use Korea Standard Time.

| Dates | Activity |
| --- | --- |
| November 30–December 6, 2026 | Recruit participants, obtain consent, verify the APK and instructions, and confirm telemetry receipt. |
| December 2–4, 2026 | Conduct independent external sessions and assigned in-class testing. |
| December 5–6, 2026 | Triage issues, distribute necessary fixes, and repeat affected scenarios. |
| December 7, 2026 | Analyze results and document remaining limitations. |

### 2.3 Distribution

We will conduct an **invitation-based closed external beta** because device compatibility, gaze accuracy, and prediction-service availability still require validation.

Participants will receive:

- A restricted APK download link.
- Installation and permission instructions.
- Task cards.
- A feedback and bug-reporting form.

Installation will not require Android Studio or ADB. The team will verify the complete installation flow on a non-development phone before distribution.

Participants may consult the written guide. Live assistance and touch intervention during gaze tasks will be recorded, and affected trials will remain in the results.

## 3. Test Procedure and Scenarios

Each tester will complete one approximately **40-minute session** on their own phone, including setup and feedback. If possible, testers will repeat a short selection and scrolling block on a second day.

Initial installation, Android permission dialogs, and entering the designated test conversation may use touch. Gaze-control portions will be evaluated separately.

| Scenario | Task and actions | Expected result and measurement | Time budget |
| --- | --- | --- | --- |
| **B1 — Independent setup and tutorial** *(extends S1)* | Install NoTouch, grant required permissions, enable its accessibility service, complete nine-point calibration and the subsequent check, and follow the tutorial. | Reach the tutorial completion screen without live assistance. Record setup time, calibration retries, failed steps, and assistance. | 15 min |
| **B2 — Dwell selection** *(extends S2)* | Perform five predefined selections on non-sensitive screens, including opening an app and selecting visible controls. Keep the task sequence fixed for each device. | The intended control activates using approximately one-second dwell. Record success, unintended activations, retries, and touch assistance for each trial. | 5 min |
| **B3 — Four-direction scrolling** *(extends S3)* | Use the edge controls for five scrolling trials: two vertical directions, two horizontal directions on a suitable multipage screen, and one repeated direction. | The screen moves as intended. Record direction, success, unintended scrolling, and screen compatibility. | 5 min |
| **B4 — AI-assisted messaging** *(extends S4)* | In a self-chat or designated test conversation, enter “약속 시간을 4”, inspect predictions, and complete a message meaning “약속 시간을 4시로 변경하자.” Then select “감사합니다” from saved phrases. Deliberately activate the messaging app’s Send control for each message. | Both messages reach the designated conversation. Record time, useful predictions, corrections, editor problems, and assistance. Selecting a prediction alone does not count as sending. | 12 min |
| **B5 — Tracking interruption and recovery** *(extends S5)* | During active control, look away while leaving the camera running, producing approximately 20 seconds of continuous recognition loss. Follow the guidance to restore tracking or take a break. | Help appears under eligible tracking-loss conditions, and the user can recover or pause. Record time, outcome, and assistance. Touch recovery is permitted when gaze is unavailable and will be recorded. | 3 min |

The recovery prompt depends on continued fresh camera observations and an eligible control state. A stalled camera pipeline will be recorded separately from recognition loss.

Unsupported third-party screens will be reported explicitly. Substitute screens may be used, but original compatibility failures will remain in the record.

## 4. Telemetry and Instrumentation Plan

The v65 implementation includes Firebase Analytics events, Firebase Crashlytics with NDK crash capture, and a local recent-event export. Instrumentation is implemented, but real-device event delivery, crash/ANR reporting, and live ANR-rate aggregation have **not yet been verified**. It does **not** automatically measure intended task completion, prediction quality, or confirmed message delivery. These outcomes will be collected through structured participant records.

| Metric | Definition and calculation | Source |
| --- | --- | --- |
| **Participation and setup completion** | Unique enrolled participant IDs; independent B1 completions divided by B1 attempts. Installation failures are reported separately. | Recruitment record and task form. Process-session IDs will not be counted as unique people. |
| **Calibration application** | `calibration_apply` events with `applied = 1` divided by all `calibration_apply` events. Starts that never reach application are also reported. | Existing `calibration_start`, `calibration_review`, and `calibration_apply` events. |
| **Task completion and time** | Successful independent attempts divided by all initiated attempts, by scenario. Time runs from task start to completion or abandonment. | Participant task form and timers. |
| **Gesture dispatch outcomes** | Completed, rejected, blocked, and cancelled outcomes by action type. Completion rate is completed divided by completed-or-rejected outcomes; blocks and cancellations are reported separately. | Existing `control_result` events, checked to avoid double-counting intermediate request events. |
| **Unintended actions** | Reported unintended selections or scrolls per five-minute B2–B3 control block. | Task form. Gesture completion does not establish user intent. |
| **Tracking availability and latency** | Missing-point frames divided by delivered frames; stale frames divided by delivered frames; distribution of per-window p95 processing/delivery latency. | Existing `gaze_window` and `gaze_sample` events. Calibration and tracking are analyzed separately where identifiable. |
| **Crash reports** | Fatal Java/Kotlin and native crashes, with stack/exception information, build, device/OS, session metadata, and feature breadcrumbs. Report participant-observed stability separately; missing reports do not prove crash-free operation. | Crashlytics and Crashlytics NDK are integrated. Real-device report receipt remains pending; stripped third-party native libraries may limit symbol detail. |
| **ANR rate — target <1%** | Distinct Firebase sessions containing an ANR divided by distinct eligible collected Firebase sessions, for the same build and reporting period, restricted to Android 11+. Older Android versions are unsupported for this metric, not zero-ANR observations. Report numerator and denominator; no eligible data means insufficient evidence. | Crashlytics system ANR reports plus Firebase sessions export. A BigQuery SQL query is prepared; live execution and scheduled aggregation are not complete. This session-based team KPI differs from Google Play's user-based ANR rate. |
| **Feature usage** | Count `feature_usage` events grouped by `feature` (`count = 1`): gaze tracking start, calibration start, click/scroll request, writing-panel open, voice-input start, text-insert request, and AI-prediction request. Requests are not successful task completions. | Derived Analytics events. Intermediate and terminal callbacks must not be counted as additional uses. |
| **Technical response time** | `response_time` records `operation`, `duration_ms`, and `result` for gesture dispatch-to-callback, text insertion-to-result, and AI/config HTTP requests. Report mean/p95 by operation and outcome, including failures. | Instrumented in v65. Gesture timing includes the gesture duration but excludes dwell waiting. HTTP timing excludes debounce/queue time and rendering, so it is not end-to-end visible-result latency. |
| **Tracking errors and reported stability** | `frame_error` counts by exception class, `tracking_wait` counts, and participant-reported crash-free sessions divided by all started sessions. Unknown outcomes remain unknown. | Existing Analytics events and participant reports. A camera watchdog wait is **not an OS ANR** and must not be counted as one. |
| **AI usefulness and end-to-end response time** | Useful responses divided by valid reviewed responses; successful responses divided by scripted requests; request-to-visible-result time. | Fixed-prompt evaluation sheet and participant records. HTTP telemetry supports diagnosis but does not replace human quality ratings or visible-result timing. |
| **Recovery success** | Participants completing B5 within three minutes divided by participants attempting B5. Assisted and independent outcomes are reported separately. | Task form and supporting tracking events. |

Before distribution, the team will verify that the APK includes `app/google-services.json` for Firebase project `notouch-team-17` and Android package `dev.gazedot`, and that real events arrive in DebugView. This file is ignored by Git: pulling main alone does not supply it, and a build without it can succeed without uploading telemetry. v65 passed 224 automated tests and lint with zero errors; this is not evidence of remote receipt.

On a disposable test build/device, verify one fatal crash and one real OS ANR, restart the app, and confirm reports in Crashlytics. Exclude intentionally induced failures from release KPI reporting. Verify normal feature/response events and persisted opt-out behavior as well.

Crashlytics and Firebase sessions export have been linked to BigQuery in `asia-northeast3` (Seoul), with streaming disabled. Export delivery and table contents have not yet been verified. Google Cloud account setup remains blocked by its commercial-use requirement; no scheduled aggregation or cloud alert has been created. Therefore, **no measured ANR percentage or achievement of the <1% target is claimed**. Late uploads can change historical results; recent incomplete periods must not be treated as final.

Implementation details and the prepared query: [telemetry documentation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/f38f60a/docs/telemetry.md) and [ANR session-rate SQL](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/f38f60a/docs/telemetry-anr-rate.sql). The cloud connection status above is newer than the status recorded in that code commit.

The local export retains only the latest **300 events in memory**. It is a short diagnostic snapshot, not a complete session archive. Participants may share it promptly after a problem if they consent.

### 4.1 Consent and Privacy

The baseline enables telemetry by default unless an earlier opt-out is saved. Consent information will therefore be provided **before first launch**, explaining collection and the existing disable setting. A telemetry-free build will be provided when needed; participation will not require analytics upload.

Gaze processing runs on the device. Custom telemetry does not deliberately log camera images, audio, message text, other-app labels/package names, biometric landmark features, or API keys. It includes estimated gaze coordinates, technical timing, and standard Firebase device/app metadata. Crashlytics additionally collects exception messages and stack traces, installation/session metadata, and feature breadcrumbs; these SDK reports must be included in the privacy disclosure and checked for unintended sensitive content.

Online prediction automatically processes the current editor draft through the prediction relay and AI provider when the panel is active. We will explain this before B4 and use only supplied synthetic text in a designated test conversation. Historical documentation describing a consent dialog will not be treated as evidence of a current in-app opt-in.

Only consented, minimized records will be accessible to the team. Contact information will be stored separately from participant IDs.

Team-held raw forms and diagnostic exports will be deleted within **30 days after the final report**; aggregate findings may remain. Firebase retention will be checked and documented before collection. Disabling collection does not delete previously uploaded events.

## 5. App-Specific AI Quality Evaluation

We will evaluate **camera-based gaze estimation** and **online text prediction**.

### 5.1 Gaze Estimation

B2–B3 will measure target selection, directional control, missing predictions, and repeatability. Intended targets will be specified before each trial. Actual click positions and estimated gaze coordinates will not be treated as ground truth.

Calibration fit and same-fixation holdout error are internal diagnostics. They will not be presented as independent real-world gaze accuracy.

For an additional controlled check, each participant will attempt five known targets presented after calibration. We will report successful selections out of five, timeouts, unintended selections, and missing tracking. Success targets follow O2.

Results will be compared by device, broad lighting condition, and glasses use, without making subgroup claims unsupported by the sample.

### 5.2 Online Text Prediction

Before external testing, two team members will independently review a fixed set of total **10 synthetic Korean prompts** covering:

- Schedule changes.
- Gratitude.
- Short replies.
- Incomplete words.
- Ambiguous fragments.

The set will include the B4 prompt. Each prompt will be requested three times to expose variability.

| Dimension | Rubric |
| --- | --- |
| **Intent preservation** | 0: contradicts the prompt; 1: partly relevant or needs substantial editing; 2: preserves the intended meaning. |
| **Korean fluency** | 0: unusable; 1: understandable but awkward; 2: natural and usable. |
| **Unwarranted additions** | Pass/fail: introduces no unsupported recipient, place, time, or commitment. |
| **Technical validity** | Pass/fail: the response can be displayed and selected for the current draft without applying obsolete content. |

A response is **useful** when at least one displayed suggestion scores 2 for both intent and fluency and passes the unwarranted-additions check.

The proposed thresholds are:

- At least **80%** of valid responses contain a useful suggestion.
- At least **95%** of scripted requests return a valid response.
- **Median visible-result latency ≤5 seconds**, with **p95 ≤15 seconds**, on the recorded test network.
- **Zero stale suggestions applied** after draft changes.
- **Zero draft-loss failures**.
- **Zero sends triggered solely by prediction arrival or selection** during controlled checks.

Offline, timeout, and rapid-draft-change cases will also be checked. Prediction failure must preserve the draft and allow direct input.

Raters will resolve disagreements through review while retaining their original scores. Failures will be classified as semantic, fluency, unsupported-content, latency/network, stale-response, editor integration, or gaze-selection problems.

### 5.3 Relationship to Existing AI Testing

The supplied alpha plan contains task scenarios rather than quantitative AI evaluation results. No separate AI Module Testing evaluation set or results were identified in the inspected repository.

We will establish the fixed set above as the documented baseline and cross-reference any separately maintained AI Module Testing report before final publication. Automated regression tests will not be presented as evidence of human-rated AI quality.

Beta participants will rate usefulness on supplied prompts and identify failure categories. Synthetic reproductions of reported failures will be added to regression evaluation without collecting private conversations or replacing the original evaluation set.

## 6. Feedback and Bug Handling

After testing, participants will complete a short form covering:

- Setup clarity.
- Perceived gaze control.
- Unintended actions.
- Prediction usefulness.
- Fatigue.
- Willingness to use NoTouch again.

Optional ten-minute interviews will clarify recurring problems.

The feedback form will be the primary reporting channel. Reports will request the build number, device and Android version, scenario, expected and actual behavior, approximate time, and reproduction steps.

Screenshots and diagnostic exports will be optional and should exclude personal content.

The team will create a GitHub issue for each actionable defect, link duplicates, and assign an owner.

| Priority | Examples | Handling |
| --- | --- | --- |
| **P0 — Critical** | Unintended message sending, private-data exposure, or inability to stop active control. | Suspend distribution or the affected task immediately; require verification before resuming. |
| **P1 — High** | Reproducible crash, blocked setup, unusable core gaze control, or draft loss. | Triage within 24 hours; prioritize a fix before further affected testing. |
| **P2 — Medium** | Recoverable wrong selection, intermittent prediction failure, or unclear recovery instructions. | Assign an owner and planned fix; document workarounds. |
| **P3 — Low** | Cosmetic defects or minor wording problems. | Track for a later release. |

A fix will be verified by reproducing the original issue, adding an appropriate regression check where useful, and repeating the affected scenario on the reporting device or a comparable device.

Changes to shared gaze or editor behavior will trigger related scenario checks. An issue will close only after verification is recorded.

## 7. Analysis and Change Control

The final report will present:

- Participant counts and device coverage.
- Per-scenario completion and assistance.
- Completion times and unintended actions.
- AI rubric results and prediction availability.
- Stability and recovery outcomes.
- Unresolved issues and limitations.

External and in-class results will remain separate.

Failed, abandoned, and assisted attempts will remain visible. Missing telemetry will not be interpreted as success, and gesture dispatch will not be equated with successful user intent.

Each objective will be marked **met**, **not met**, or **insufficient evidence** against its original threshold.

Later changes to builds, tasks, dates, or thresholds will be recorded with their date and reason, preserving this original plan.
