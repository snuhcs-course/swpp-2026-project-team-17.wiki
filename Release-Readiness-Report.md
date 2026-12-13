# NoTouch — Release Readiness Report

## 1. Executive Summary and Release Decision

NoTouch is an Android application that enables gaze-based interaction with other apps and provides AI-assisted text entry. This report evaluates release readiness using beta-user responses, implemented changes, and existing regression-test evidence.

### Evaluation scope

| Item | Details |
|---|---|
| Reviewed source revision | `378bba9` — navigation/recovery integration, December 7, 2026 |
| Version declared at that revision | versionCode `82`, versionName `0.18.2-scroll-above-navigation` |
| Evaluated beta APK | **[CONFIRM: commit and APK SHA-256 actually distributed to testers. The reviewed source revision must not automatically be treated as the tested build.]** |
| Beta testing period | **[CONFIRM: start and end dates]** |
| Completed beta questionnaires | 4 |
| In-class / external participants | **[CONFIRM: participant counts for each group]** |
| Intended-user representation | **[CONFIRM: whether participants included people with limited hand mobility]** |
| Original evaluation criteria | **[CONFIRM: link to the submitted Beta Testing Plan]** |

The workbook contains four completed responses and one blank tester worksheet. Only the four completed responses are included in this analysis.

### Proposed release decision: No-Go for general public release

All four respondents completed installation/setup and the combined recovery/pause task. However, gaze selection succeeded in 6 of 20 attempts, scrolling in 11 of 20 attempts, and AI-assisted messaging in 4 of 11 attempts. Some participants reported using touch during app navigation or messaging.

These results do not yet establish reliable independent hands-free use. The main remaining barriers are gaze instability, difficulty selecting small targets, calibration and posture demands, and incomplete text-entry workflows.

The team recommends continued supervised evaluation rather than general public release.

**[CONFIRM: finalize this decision after incorporating the telemetry and AI-quality sections and comparing results with the original Beta Testing Plan thresholds.]**

---

## 2. Quantitative Evaluation

### 2.1 Beta Workflow Results

The following results are aggregated from the four completed beta questionnaires. They are participant-reported workflow results, not automatically collected telemetry.

| Metric | Definition | Beta result | Original target / assessment |
|---|---|---|---|
| Setup completion | Participants reporting successful installation/setup | 4/4 participants | **[CONFIRM: original target]** |
| Setup time | Reported time to complete installation/setup | Under 1 min; 2 min; approximately 2–3 min; 3 min | Approximate self-reports |
| Gaze-selection success | Successful selections divided by the five requested attempts per participant | 6/20 attempts — **30%** | **[CONFIRM: original target]** |
| Scrolling success | Successful scrolls divided by the five requested attempts per participant | 11/20 attempts — **55%** | **[CONFIRM: original target]** |
| Unintended clicks | Reported count during each participant’s five-minute click test | 32 total; **8 per participant on average** | **[CONFIRM: original threshold]** |
| Unintended scrolls | Reported count during each participant’s five-minute scroll test | 14 total; **3.5 per participant on average** | **[CONFIRM: original threshold]** |
| AI-assisted messaging completion | Reported successful messages divided by attempted messages | 4/11 attempts — **36.4%** | Includes possible touch assistance |
| Recovery/pause completion | Participants reporting success on the combined interruption-response task | 4/4 participants | Does not establish independent success for every recovery path |
| Recovery/pause time | Reported time for the combined task | Approximately 1 minute for each participant | Approximate self-reports |
| Calibration retries | Reported retry count | 3, 3, approximately 5, and 5 | **[CONFIRM: original target]** |
| AI-prediction usefulness | Mean response on a 1–5 scale; higher is better | **3.5/5** | User perception, not model accuracy |
| Eye/body fatigue | Mean response on a 1–5 scale; higher means more fatigue | **3.75/5** | Indicates remaining usability burden |
| Intention to use again | Mean response on a 1–5 scale; higher is greater willingness | **3.75/5** | Exploratory result from four respondents |

#### Interpretation

Setup and interruption handling were achievable for all respondents. Scrolling had a higher observed success rate than individual target selection, but both remained unreliable across the tested attempts.

AI-assisted messaging produced one successful message per participant, although the number of attempts differed. This is evidence of partial workflow completion, not proof of reliable hands-free communication.

One participant explicitly reported improvement over alpha testing in selection, scrolling, calibration, and the larger text-entry interface. This is encouraging qualitative feedback, but it does not establish a measured improvement across the participant group.

#### Limitations

- The sample consists of four completed questionnaires.
- Results and times were self-reported, with some approximate values.
- Participants used different apps, including Google Maps, messaging apps, a notes app, and KakaoTalk.
- Two participants explicitly reported touch use during navigation or messaging. The questionnaire does not identify assistance for each individual attempt.
- The 36.4% messaging completion rate must therefore not be described as an unassisted hands-free success rate.
- Messaging time entries do not consistently distinguish successful-message time from total session time, so a pooled per-message latency is not reported.
- The questionnaire combines recovery and pause into one item; it does not separately establish success for every recovery/resume path.
- Build identity, testing dates, participant classification, and compliance with the original test conditions require confirmation.
- Alpha and beta messaging tasks used different reporting formats. A direct percentage-point improvement should not be claimed.

**Evidence:** [CONFIRM: upload/link “Beta Testing - NoTouch.xlsx”, worksheets “Tester 01”–“Tester 04”.]

### 2.2 Quantitative Telemetry Analysis

#### Evidence scope and interpretation

The original [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-17/wiki/Beta-Testing-Plan) defines the acceptance criteria below. The implementation provides usage, response-time, tracking, and reliability instrumentation, but the available report evidence does not include a build-matched beta telemetry export with an observation period and session denominator. Accordingly, unavailable measurements are reported as **not established**, not zero or passed. The four beta questionnaires in Section 2.1 are participant-reported workflow evidence; they are not four verified Firebase sessions.

| Metric | Original requirement / definition | Available evidence and assessment |
|---|---|---|
| Feature usage | Count `feature_usage` by feature and build; distinguish requests from completed tasks. No numerical acceptance threshold. | Instrumentation covers tracking/calibration starts, click/scroll requests, writing, voice input, text insertion, and AI requests. Evaluation-period event counts are not available in the supplied evidence; usage totals are not established. |
| Technical response time | Report mean and p95 of `response_time.duration_ms` by operation and outcome, including failures. No separate numerical acceptance threshold. | Gesture, text-insertion, and HTTP timing are instrumented. No build-matched event-level distribution is available; mean/p95 are not established. HTTP timing excludes queue/debounce and rendering and cannot establish visible-result latency. |
| Participant-reported crash-free sessions | At least **90% of all started sessions**. Unknown outcomes remain unknown. | The report does not establish all started sessions and their crash outcomes. Questionnaire completion or successful setup does not prove a crash-free session. Threshold compliance is not established. |
| Crash reports | Report fatal Java/Kotlin/native failures with build, device/OS and diagnostic context. | Crashlytics/NDK integration is documented. A final-build crash-report export and confirmed device receipt are not supplied; no crash-free claim is made. |
| Original ANR rate | **<1%**: distinct eligible Firebase sessions containing an ANR / distinct eligible collected Firebase sessions, for the same build and period on Android 11+. | Neither the matched numerator nor denominator is available. The original Firebase-session KPI is not established; absent reports do not mean 0%. |
| Tracking availability | Missing/stale points per delivered frame and per-window latency, separated by phase. | `gaze_sample` and `gaze_window` provide estimated coordinates and technical diagnostics. No beta aggregate is supplied. These records do not contain actual fixation ground truth. |

#### Alternative ANR measure and collection limitations

The later implementation provides a separate ANR-termination relay: on a subsequent launch, Android 11+ process-exit history identifies ANR terminations, which are associated with recorded process sessions and uploaded to an authenticated endpoint for deduplicated aggregation. Its measure is **ANR-terminated eligible uploaded process sessions / eligible uploaded process sessions**, filtered to the same build and period.

This is an **alternative measure**, not the originally planned Firebase-session ANR rate and not Google Play's user-based rate. It can miss non-terminating ANRs, sessions never uploaded, and terminations not observed on a subsequent launch. Opt-outs, network availability, and bounded local history affect coverage; late uploads can revise results. No matched beta relay export is included here, so no alternative percentage or satisfaction of the original <1% criterion is claimed.

The [telemetry design](https://github.com/snuhcs-course/swpp-2026-project-team-17/wiki/Design-Documentation#329-telemetry-and-reliability-instrumentation) and [implementation notes](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/docs/telemetry.md) document collection and its limits. Firebase configuration must be included in the tested APK; a successful build alone does not prove remote delivery. The local recent-event export retains only 300 in-memory events and is not a complete session archive. Watchdog waits and tracking loss are not OS ANRs. Intentionally induced crash/ANR checks must be excluded from release KPIs.

#### Readiness conclusion and required evidence

Telemetry implementation is present, but **quantitative reliability and performance acceptance remains unverified**. Before a public-release decision, retain the actual tested APK hash/commit, reporting period, eligible session counts, collection exclusions, and received event/report exports. Verify normal events and controlled crash/ANR delivery on a disposable build; then report usage counts and operation/outcome-specific timing from the evaluation build. Calculate the original Firebase KPI only with its required session data, or explicitly document the alternative metric and coverage deviation. An empty dataset must remain “insufficient evidence.”

---

## 3. App-specific AI Quality Evaluation

### 3.1 Gaze Estimation and Personal Calibration

Beta results show **6/20 successful selections (30%)** and **11/20 successful scrolls (55%)**, below the original **80%** targets for each task. Reported unintended actions averaged **8 clicks** and **3.5 scrolls** per participant's five-minute control block, compared with the planned maximum of **one unintended action per block**. Touch assistance was not identified for every attempt; these figures must not be labelled unassisted success rates.

Feedback about jitter, posture maintenance, repeated calibration and small-target selection indicates remaining difficulties in practical gaze control. These are **end-to-end interaction results**, combining gaze estimates, personal calibration, filtering, UI target size, dwell and gesture handling. They do not isolate model accuracy or establish pixel/angular gaze error. Calibration-fit and same-fixation holdout diagnostics likewise do not replace a controlled post-calibration target test.

The findings do not establish sufficiently reliable gaze control for independent public use. A matched evaluation should specify intended targets in advance and record successful selections, timeouts, missing tracking, unintended actions and assistance. Earlier single-user pilots (27/30 clicks and 12/12 scroll attempts) used different procedures and remain separate historical evidence; they are not pooled with beta results or used to override them.

### 3.2 AI Text Prediction

Beta participants rated prediction usefulness **3.5/5**, while the messaging workflow succeeded in **4/11 attempts (36.4%)**, including possible touch assistance. These findings suggest that predictions can be useful, but the end-to-end messaging workflow remains difficult. Completion combines prediction quality with gaze selection and text-entry usability; it is not a standalone measure of language-model accuracy.

The original plan specified **10 synthetic Korean prompts, three requests per prompt (30 requests), and two independent raters**. A response is useful only if at least one displayed suggestion scores **2/2 for intent preservation**, **2/2 for Korean fluency**, and passes the **no unwarranted additions** check. Original rater scores should be retained when disagreements are resolved.

| Planned controlled criterion | Original threshold | Evidence and assessment |
|---|---|---|
| Useful responses | At least **80% of valid responses** contain a useful suggestion under the rubric. | No prompt-level, two-rater results are supplied. **Not established.** The 3.5/5 questionnaire mean is not this percentage. |
| Valid responses | At least **95% of scripted requests** return a valid response. | No 30-request validity record is supplied. **Not established.** If all 30 requests are used, at least 29 valid responses are needed. |
| Request-to-visible-result latency | Median **≤5 s**, p95 **≤15 s**, on the recorded network. | No visible-result timing series is supplied. **Not established.** Technical HTTP duration is not an equivalent measurement. |
| Stale suggestions applied after draft changes | **Zero** during controlled checks. | No completed controlled-case record is supplied. **Not established**, rather than zero observed failures. |
| Draft-loss failures | **Zero** during controlled checks. | No completed controlled-case record is supplied. **Not established.** |
| Sends caused solely by prediction arrival or selection | **Zero** during controlled checks. | No completed controlled-case record is supplied. **Not established.** |

This report does not claim that the planned controlled study was conducted. Automated regression tests can support specific implementation behavior, but do not substitute for semantic ratings, network-specific visible latency, or complete device workflow checks. Offline, timeout and rapid draft-change cases must retain the draft and permit direct input; their final-build outcomes should be recorded separately from language quality.

### 3.3 AI Release Assessment

Neither AI component has sufficient evidence for unrestricted independent use. Gaze interaction falls below the planned task-success thresholds in the observed beta attempts; text predictions have some perceived value, but controlled quality, latency and failure-safety acceptance is not established. These findings support continued supervised evaluation and the report's proposed **No-Go for general public release**.

Further evaluation should separate semantic/fluency errors, unsupported additions, network/latency failures, stale-response or editor-integration defects, and gaze-selection errors. This preserves the distinction between improving the language model's output and improving the interface through which users select that output.

---

## 4. Defects, Regression Evidence, and Test Readiness

### 4.1 Defect Status

The severity labels below are proposed for this release assessment:

- **High:** prevents reliable completion of a core hands-free task.
- **Medium:** creates substantial friction or limits supported workflows.

An implemented change is not automatically classified as a verified resolution. Final status depends on evidence from the evaluated build.

| Defect / limitation | Severity | Implemented response | Current assessment |
|---|---|---|---|
| Accidental tutorial exit while attempting downward scrolling | Medium | Skip button moved to the top-right in `f54d344` | Change implemented; final-build regression verification required |
| No direct tutorial re-entry after leaving | Medium | Redo-tutorial button added in `6440698` | Change implemented; verify re-entry using valid session calibration |
| Small keyboard targets and difficult text editing | High | Larger keyboard controls, cursor buttons, spacing handling, and saved-sentence improvements integrated in `c5a756b` | Partial mitigation; beta participants still reported typing difficulty and touch assistance |
| Gaze jitter, brief tracking interruptions, and interrupted dwell | High | Calibration/selection stability changes integrated in `2968a47` | Automated coverage documented; beta evidence still shows interaction difficulty |
| Calibration progress and retry instructions are unclear | Medium | Calibration preparation guidance added | Beta feedback still reports uncertainty about remaining targets and retry reasons |
| Tutorial cannot advance | High for onboarding | Tutorial progress and four-direction practice updates exist | Reported by one beta participant; cause and resolution not established |
| System navigation confused with ordinary scrolling | Medium | Separate notification/app-drawer routing integrated in `378bba9` | Automated and emulator evidence available; target-device verification remains pending in the report |
| Posture sensitivity and fatigue | High for intended independent use | Calibration and selection improvements provide partial mitigation | Unresolved in beta feedback |
| Resuming after explicit pause requires touch | High for users unable to touch the device | Recovery guidance explicitly explains touch-based resume | Known design limitation; guidance improves clarity but does not remove the limitation |

**[CONFIRM: map each item to the team’s issue/PR links and update its status using final-build evidence.]**

### 4.2 Relevant Implementation Evidence

- [Tutorial skip-button relocation](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/f54d344)
- [Tutorial re-entry button](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/6440698)
- [Text-entry integration](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/c5a756b)
- [Calibration and selection integration](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/2968a47)
- [Navigation and recovery integration](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/378bba9)

### 4.3 Regression and Automated Test Evidence

The navigation/recovery verification report documents:

| Check | Documented result | Scope / limitation |
|---|---|---|
| JVM unit tests | **300 passed; 0 failures, errors, or skips** | Recorded for the navigation/recovery branch before integration |
| Debug APK assembly | Successful | Does not establish production deployment readiness |
| Android lint | **0 errors, 62 warnings** | Warnings remain |
| Emulator navigation checks | Notifications, app drawer, scrolling, and paused-action blocking checked | Direct-action checks, not camera-driven gaze tests |
| Samsung S23 validation | Pending in the report | Do not claim completed device coverage |
| Android instrumentation test | Not run; existing test references removed `ITrackerEngine` | Remaining test-maintenance gap |

The calibration/selection report separately documents 254 passing unit tests and successful debug assembly for v77. Coverage includes brief dwell pauses, neighbouring-target cancellation, long uncertainty, duplicate clicks, and post-gap filtering behavior.

These counts describe different test runs and must not be added together.

**[CONFIRM: attach or link test output tied to the final evaluated commit/APK. Existing branch reports must not be presented as a newly executed final-build test run.]**

Evidence:

- [Navigation/recovery verification report](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/docs/testing/navigation-recovery/README.md)
- [Calibration/selection verification report](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/docs/beta-calibration-selection.md)

### 4.4 Public-Release Blockers

Based on the available beta evidence, the proposed public-release blockers are:

1. Low gaze-selection success and frequent unintended clicks.
2. Text-entry workflows that still require touch assistance.
3. Calibration/posture demands that contribute to fatigue.
4. Incomplete verification of the final build on intended devices and with intended users.
5. Build-matched telemetry does not yet establish the original crash-free-session and ANR criteria; the planned controlled text-prediction quality, visible-latency and failure-safety criteria remain unverified (Sections 2.2 and 3).

---

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness Assessment

| Area | Assessment |
|---|---|
| Core functionality | Major workflows are implemented, but user-level reliability is insufficient for general public release. |
| Usability | Setup and recovery/pause tasks were completed by all respondents. Selection, calibration clarity, typing, and fatigue remain concerns. |
| Stability and performance | Automated checks provide useful evidence. Actual beta-session reliability and performance conclusions depend on the telemetry analysis. |
| AI quality | Final assessment depends on Section 3. Workflow success must not be treated as standalone AI accuracy. |
| Accessibility | Touch-dependent resume and reported touch assistance limit independent use by people with restricted hand mobility. |
| Privacy and security | Server-side provider-key handling and signed installation requests are documented. Final disclosure, consent behavior, telemetry configuration, and operational controls still require release review. |
| Deployment | Confirm release signing, store version requirements, production configuration, and installation/upgrade behavior for the actual release artifact. Debug-build success alone is insufficient. |

The server documentation describes signed requests and server-side provider-key storage, but installation proof is not app attestation. It also records that prediction-count limits were disabled by default. These are operational considerations for public deployment, not evidence that an exploit occurred.

[Prediction relay documentation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/server/vercel/README.md)

### 5.2 Prioritized Follow-up Plan

This is a hypothetical post-course plan. Proposed validation work below is not claimed as completed.

| Priority | Action | Rationale | Completion evidence |
|---|---|---|---|
| P0 | Improve gaze-selection stability and accidental-click prevention | Selection is central to all workflows; observed success was 30% | Repeat the planned selection tasks under matched conditions and compare success, unintended actions, and completion time against the original criteria |
| P0 | Improve independent text entry and editing | Messaging completion remained low and included touch assistance | Record each messaging attempt as unassisted, assisted, failed, or abandoned; verify the planned unassisted-completion target |
| P0 | Reproduce and resolve tutorial progression failure | A blocked tutorial prevents users from learning subsequent controls | Verify all tutorial steps, exit/re-entry paths, and completion on the supported device/build |
| P1 | Clarify calibration progress and retry reasons | Participants reported repeated retries and uncertainty | Measure retries, completion time, and whether users can explain the next required action without moderator help |
| P1 | Reduce posture sensitivity and fatigue | Maintaining the calibrated position was difficult | Evaluate supported distances, angles, lighting, and habitual glasses; compare fatigue and task completion |
| P1 | Define an accessible pause/resume strategy | Explicit pause currently requires touch to resume | Validate an intentional, reliable resume workflow with intended users or clearly document required caregiver assistance |
| P1 | Complete device-specific navigation and recovery testing | Emulator direct-action checks do not establish real gaze usability | Execute the documented navigation/recovery cases on target phones and record actual outcomes |
| P1 | Repair instrumentation tests and rerun final-build regression checks | Existing automated coverage has a documented instrumentation gap | Produce unit, build, lint, and applicable integration/instrumentation reports tied to the release commit |
| P1 | Validate telemetry and operational monitoring | Reliability and performance need measured evidence | Retain the tested build and reporting period, all started-session outcomes, eligible Android 11+ Firebase-session numerator/denominator and exclusions; verify received events and crash/ANR reports. Assess crash-free sessions >=90% and the original Firebase-session ANR rate <1%. Report usage and operation/outcome-specific mean/p95 timing; label any relay-based alternative separately (Section 2.2). |
| P1 | Complete privacy/security and deployment review | Public use introduces data-disclosure, cost, and release-configuration requirements | Verify disclosures against actual data flow, review abuse/cost controls, and test the signed release artifact |
| P2 | Expand evaluation with intended users | Four responses do not establish general usability | Run a documented study with broader device/user coverage and report assistance separately |

### 5.3 Final Conclusion

NoTouch demonstrates the feasibility of gaze-based phone interaction and AI-assisted communication. The project also shows concrete progress in tutorial navigation, text entry, selection handling, and recovery guidance.

However, implementation and automated-test success do not establish reliable independent use. Current beta evidence identifies substantial remaining difficulties in target selection, text entry, calibration, and fatigue.

General public release should therefore be deferred. A future release decision should be based on the original Beta Testing Plan criteria, verified final-build evidence, intended-user evaluation, and the completed telemetry and AI-quality assessments.

---

## Evidence and Submission Checklist

- [ ] Link the submitted Beta Testing Plan and preserve its original thresholds.
- [ ] Identify the APK actually tested using commit, version, and SHA-256.
- [ ] Confirm beta dates and in-class/external participant counts.
- [ ] Upload or link the beta workbook.
- [x] Insert telemetry analysis and AI-quality evaluation.
- [ ] Link final-build test reports and relevant issues/PRs.
- [ ] Distinguish implemented fixes from verified user-level resolutions.
- [ ] Finalize the release decision consistently across all sections.
- [x] Publish the report on the team GitHub Wiki.
- [ ] Export the final Wiki report to PDF for submission.