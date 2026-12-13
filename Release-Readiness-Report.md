# NoTouch — Release Readiness Report

## 1. Executive Summary and Release Decision

NoTouch is an Android application that supports gaze-based interaction with other apps and AI-assisted text entry. This report assesses release readiness against the original Beta Testing Plan using five completed beta questionnaires, source-code changes, and documented regression evidence.

### 1.1 Evaluation Scope

| Item | Details |
|---|---|
| Reviewed source revision | `378bba9` — navigation/recovery integration, December 7, 2026 |
| Version declared at that revision | versionCode `82`; versionName `0.18.2-scroll-above-navigation` |
| Actual distributed beta build | 0.18.2-scroll-above-navigation |
| Actual beta testing period | 2026/12/07 - 2026/12/11 |
| Completed questionnaires | **5** |
| External / in-class participant counts | 1 / 4 |
| Intended-user representation | No users with hand-mobility included for testing. |

Participants are identified only by anonymous IDs, Participant 01–05. No participant names are included.

**Participant 05 wore glasses during testing**, as confirmed by the team. This condition is recorded for interpretation, but the available evidence does not establish that glasses caused the observed difficulties.

The original plan identified an earlier baseline, commit `72d93c7`, versionCode `64`, and required the actual distributed build to be recorded. Neither that baseline nor the reviewed source revision should automatically be treated as the APK used in the beta sessions.

### 1.2 Release Decision

**Recommended decision: No-Go for general public release.**

The beta results demonstrate that some users could perform individual gaze actions and complete messages. However, the core interaction outcomes were below the original acceptance targets:

- Gaze selection: **7/25 successful attempts (28%)**, against an 80% target.
- Scrolling: **11/25 successful attempts (44%)**, against an 80% target.
- Messaging: **0/5 respondents reported completing both messages**, against an 80% participant-level target.
- Unintended actions: averages of **6.4 clicks** and **2.8 scrolls** per corresponding five-minute block, against a maximum of one.

All five respondents reported success on the combined recovery/pause item within three minutes. However, full independent onboarding, crash-free-session performance, and compliance with all planned test conditions are not established by the questionnaire.

The recommended next step is further supervised testing after improving core selection reliability, calibration usability, and independent text entry.

**Release decision: No-Go for general public release.** Beta results did not meet the original acceptance criteria for gaze selection, scrolling, and messaging. Public release will be deferred until these issues are addressed and improvements are verified through retesting.

---

## 2. Quantitative Evaluation

### 2.1 Beta Workflow Results

#### Data Source and Analysis Rules

This analysis uses the five completed responses in the updated beta questionnaire workbook. These are participant-reported outcomes, not automatically collected telemetry.

Failed, abandoned, and potentially assisted attempts remain in the reported totals. No response is excluded because of poor performance.

The original plan requires external and in-class results to remain separate. The tables below describe all five available responses until group membership is confirmed.


#### Participant-Level Results

| Anonymous ID | Installation/setup report | Calibration retries | Selection successes | Scroll successes | Unintended clicks / scrolls | Successful / attempted messages | Recovery/pause report |
|---|---|---:|---:|---:|---:|---:|---|
| Participant 01 | Completed; under 1 min | 3 | 2/5 | 3/5 | 8 / 4 | 1/2 | Success; approximately 1 min |
| Participant 02 | Completed; 2 min | 3 | 1/5 | 1/5 | 11 / 6 | 1/2 | Success; approximately 1 min |
| Participant 03 | Completed; approximately 2–3 min | Approximately 5 | 1/5 | 4/5 | 5 / 1 | 1/4 | Success; approximately 1 min |
| Participant 04 | Completed; 3 min | 5 | 2/5 | 3/5 | 8 / 3 | 1/3 | Success; approximately 1 min |
| Participant 05 | Completed with a qualification that operation was poor; approximately 5 min | 20 or more | 1/5 | 0/5 | 0 / 0 | 0/3 | Success; described as immediate |

**Participant 05 tested while wearing glasses.** The participant reported that the cursor remained in a corner. Therefore, their zero unintended clicks and scrolls must not be interpreted as successful or stable control.

Installation/setup responses do not prove completion of calibration and the tutorial. Participant 01 separately reported being unable to advance through the tutorial.

#### Comparison with Original Acceptance Criteria

| Objective / metric | Original acceptance criterion | Observed evidence | Assessment |
|---|---|---|---|
| **O1 — Independent onboarding** | At least 80% of external testers complete installation, permissions, calibration, and the tutorial within 15 minutes without live assistance | All five reported installation/setup completion, although Participant 05 qualified it as poorly functioning. Full independent tutorial completion is not established; Participant 01 reported being unable to advance. | **Insufficient evidence to establish O1.** Setup completion alone is not the planned B1 endpoint. |
| **O2 — Gaze selection** | At least 80% of trials succeed without touch assistance | **7/25 (28%)** reported successes; assistance is not recorded per attempt | **Not met in the available sample.** Even the reported success total is below the threshold. |
| **O2 — Scrolling** | At least 80% of trials succeed without touch assistance | **11/25 (44%)** reported successes | **Not met in the available sample.** |
| **O2 — Unintended actions** | Average unintended actions no greater than one per five-minute control block | Click blocks: **32 total, mean 6.4**. Scroll blocks: **14 total, mean 2.8**. | **Not met.** Both averages exceed the threshold. |
| **O3 — Messaging workflow** | At least 80% of external testers complete both scripted messages within 12 minutes without touch assistance after entering the conversation; predictions must also meet Section 5 criteria | Four respondents reported one successful message each; one reported none. **0/5 reported two successful messages.** | **Not met among recorded respondents.** Confirm external-group membership and adherence to the scripted tasks. |
| **O4 — Crash-free operation** | At least 90% of started sessions are reported crash-free | Started-session counts and explicit crash-free outcomes are not available in the questionnaire | **Insufficient evidence.** Missing crash reports cannot establish crash-free operation. |
| **O4 — Recovery** | At least 80% of external testers complete B5 within three minutes | **5/5** reported recovery/pause success within three minutes | **Numerical threshold met in the reported sample.** Confirm external-group membership, B5 execution, and assistance. O4 as a whole remains unverified because crash-free evidence is missing. |

For five external participants, the original 80% participant-level threshold requires at least four successes. This rule applies only after confirming that the relevant respondents belong to the external group.

The supplementary attempt-level messaging result is **4/14 (28.6%)**. It is not the original O3 metric and must not be described as an unassisted hands-free success rate.

#### Subjective Experience

All items use a 1–5 scale.

| Item | Mean | Interpretation |
|---|---:|---|
| Setup-instruction clarity | **3.8/5** | Higher means easier to understand |
| Ease of gaze selection | **2.4/5** | Higher means easier |
| Ease of scrolling | **2.8/5** | Higher means easier |
| AI-prediction usefulness | **3.2/5** | Higher means more useful |
| Eye/body fatigue | **3.6/5** | Higher means more fatigue |
| Willingness to use again | **3.2/5** | Higher means greater willingness |

The original plan did not assign pass/fail thresholds to these ratings or to calibration retry counts. They are descriptive findings.

The AI-usefulness rating is also not equivalent to the planned controlled AI criterion requiring useful suggestions in at least 80% of valid responses.

#### Interpretation and Limitations

The strongest reported result was completion of the recovery/pause task. Some participants also perceived improvements over alpha testing, including better calibration, scrolling, and the larger text-entry interface.

Nevertheless, selection and scrolling remained below their planned targets. Participant 05 reported 20 or more calibration retries, a cursor stuck in a corner, and no successful scrolling or messaging. This is a significant failure case that must remain in the analysis.

The evidence has the following limitations:

- Five responses cannot establish population-wide reliability.
- Outcomes and times were self-reported and sometimes approximate.
- Participants used different apps; the reported apps included Google Maps, messaging apps, a notes app, and KakaoTalk. Participant 05 did not specify an app.
- Two respondents explicitly reported touch use during navigation or messaging. Assistance was not recorded for each attempt.
- Blank assistance fields do not prove independent completion.
- The plan required sending both scripted messages in a designated conversation. The responses do not establish consistent adherence to that procedure or independently verify delivery.
- The questionnaire combines recovery and pause. Under B5, either recovery or taking a break is permitted, and touch recovery is allowed when gaze is unavailable. Assisted and independent outcomes should still be separated.
- Messaging times do not consistently distinguish total task time from successful-message time; no pooled per-message latency is calculated.
- The glasses condition for Participant 05 is team-confirmed. There is no matched with/without-glasses comparison, so a causal effect cannot be inferred.
- The identity of the tested APK, participant groups, device coverage, and actual test dates require confirmation.

#### Deviations and Change Control

The original plan proposed:

- Five external testers, with a minimum of three, separately from approximately three in-class testers.
- At least two phone models.
- Independent sessions on December 2–4, fixes/retesting on December 5–6, and analysis on December 7.
- Trial-level records of success, assistance, unintended actions, and failures.

The available workbook confirms five responses but does not establish all of these conditions. It records aggregate counts rather than complete trial-level logs.

Five participants completed the beta questionnaire: 1 external, 4 in-class participants. Testing took place on 2026/12/07-2026/12/11 . Participant 05 wore glasses. Results were recorded as aggregate counts, so assistance and task adherence could not be verified for every attempt. Original acceptance thresholds were unchanged.

### 2.2 Quantitative Telemetry Analysis

#### Evidence scope and interpretation

The original [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-17/wiki/Beta-Testing-Plan) defines the acceptance criteria below. The implementation provides usage, response-time, tracking, and reliability instrumentation, but the available report evidence does not include a build-matched beta telemetry export with an observation period and session denominator. Accordingly, unavailable measurements are reported as **not established**, not zero or passed. The five beta questionnaires in Section 2.1 are participant-reported workflow evidence; they are not five verified Firebase sessions.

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

Beta results show **7/25 successful selections (28%)** and **11/25 successful scrolls (44%)**, below the original **80%** targets for each task. Reported unintended actions averaged **6.4 clicks** and **2.8 scrolls** per participant's five-minute control block, compared with the planned maximum of **one unintended action per block**. Touch assistance was not identified for every attempt; these figures must not be labelled unassisted success rates.

Feedback about jitter, posture maintenance, repeated calibration and small-target selection indicates remaining difficulties in practical gaze control. These are **end-to-end interaction results**, combining gaze estimates, personal calibration, filtering, UI target size, dwell and gesture handling. They do not isolate model accuracy or establish pixel/angular gaze error. Calibration-fit and same-fixation holdout diagnostics likewise do not replace a controlled post-calibration target test.

The findings do not establish sufficiently reliable gaze control for independent public use. A matched evaluation should specify intended targets in advance and record successful selections, timeouts, missing tracking, unintended actions and assistance. Earlier single-user pilots (27/30 clicks and 12/12 scroll attempts) used different procedures and remain separate historical evidence; they are not pooled with beta results or used to override them.

### 3.2 AI Text Prediction

Beta participants rated prediction usefulness **3.2/5**, while the messaging workflow succeeded in **4/14 attempts (28.6%)**, including possible touch assistance. These findings suggest that predictions can be useful, but the end-to-end messaging workflow remains difficult. Completion combines prediction quality with gaze selection and text-entry usability; it is not a standalone measure of language-model accuracy.

The original plan specified **10 synthetic Korean prompts, three requests per prompt (30 requests), and two independent raters**. A response is useful only if at least one displayed suggestion scores **2/2 for intent preservation**, **2/2 for Korean fluency**, and passes the **no unwarranted additions** check. Original rater scores should be retained when disagreements are resolved.

| Planned controlled criterion | Original threshold | Evidence and assessment |
|---|---|---|
| Useful responses | At least **80% of valid responses** contain a useful suggestion under the rubric. | No prompt-level, two-rater results are supplied. **Not established.** The 3.2/5 questionnaire mean is not this percentage. |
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

### 4.1 Severity and Status Rules

This report follows the original Beta Testing Plan:

| Severity | Definition / examples |
|---|---|
| **P0 — Critical** | Unintended message sending, private-data exposure, or inability to stop active control |
| **P1 — High** | Reproducible crash, blocked setup, unusable core gaze control, or draft loss |
| **P2 — Medium** | Recoverable wrong selection, intermittent prediction failure, or unclear recovery instructions |
| **P3 — Low** | Cosmetic defects or minor wording problems |

The assignments below are proposed triage classifications. They should be confirmed through reproduction.

A code change is not a verified resolution. Under the original plan, issue closure requires recorded verification of the original failure and the affected scenario.

### 4.2 Defect and Improvement Summary

| Problem | Proposed severity | Implemented response / evidence | Current status |
|---|---|---|---|
| Tutorial skip button interferes with downward scrolling | P2 | Moved to the top-right in `f54d344` | Implemented; verify on the evaluated build |
| Tutorial cannot advance | P1 | Tutorial progress and four-direction practice updates exist | Reported by Participant 01; cause and resolution not established |
| Users cannot directly restart the tutorial | P2 | Redo-tutorial button added in `6440698` | Implemented; final-build re-entry verification needed |
| Difficult keyboard selection and editing | P1 where messaging becomes unusable | Larger keyboard controls, cursor movement, spacing, and saved-sentence improvements integrated in `c5a756b` | Partially mitigated; beta messaging remained below target |
| Gaze jitter and interrupted selection | P1 where core control becomes unusable; isolated recoverable errors may be P2 | Calibration/selection stability changes integrated in `2968a47` | Automated evidence exists; user-level reliability remains insufficient |
| Cursor stuck in a corner with repeated calibration | P1 | No verified resolution linked to this beta report | Participant 05 reported 20 or more retries, 0/5 scrolling success, and 0/3 messaging success; reproduction required |
| Unclear calibration progress and retry reasons | P2 | Preparation guidance added | Beta feedback still identifies confusion |
| System navigation confused with ordinary scrolling | P2 | Separate navigation/recovery routing integrated in `378bba9` | Automated and emulator checks documented; target-device verification pending in the report |
| Posture sensitivity and fatigue | P1 when it prevents core task completion | Calibration/selection improvements provide partial mitigation | Unresolved usability limitation in beta feedback |
| Explicit pause requires touch to resume | P2 guidance issue; broader accessibility limitation | Recovery guidance explains the required touch action | Known design limitation; does not automatically fail B5, which permits touch recovery |

The questionnaires do not establish a confirmed P0 incident. This must not be interpreted as proof that all P0 failure modes have been tested or excluded.
Fixes are referenced through implementation commits and verification reports. Remaining defects and their verification status are summarized in the table above.

### 4.3 Source-Code Evidence

- [Tutorial skip-button relocation](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/f54d344)
- [Tutorial restart button](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/6440698)
- [Text-entry integration](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/c5a756b)
- [Calibration and selection integration](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/2968a47)
- [Navigation and recovery integration](https://github.com/snuhcs-course/swpp-2026-project-team-17/commit/378bba9)

These changes demonstrate implementation progress. Whether a particular beta response occurred before or after a fix depends on the participant’s actual APK and test date.

### 4.4 Regression and Automated-Test Evidence

| Check | Documented result | Scope / limitation |
|---|---|---|
| Navigation/recovery JVM tests | **300 passed; 0 failures, errors, or skips** | Recorded for the integration branch; final evaluated APK linkage must be confirmed |
| Debug APK assembly | Successful | Not evidence of store-release readiness |
| Android lint | **0 errors, 62 warnings** | Warnings remain |
| Emulator navigation checks | Notifications, app drawer, scrolling, and paused-action blocking checked | Direct-action checks, not camera-driven gaze evaluation |
| Samsung S23 validation | Pending in the verification report | Do not claim completed target-device coverage without additional evidence |
| Existing Android instrumentation test | Not run; references removed `ITrackerEngine` | Test-maintenance gap remains |

A separate calibration/selection report documents **254 passing unit tests** and successful debug assembly for v77. Coverage includes brief dwell pauses, neighbouring-target cancellation, long uncertainty, duplicate clicks, and post-gap filtering.

These counts represent different runs and must not be added together. Neither test count measures human gaze accuracy.

Evidence:

- [Navigation/recovery verification](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/docs/testing/navigation-recovery/README.md)
- [Calibration/selection verification](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/docs/beta-calibration-selection.md)

The team confirmed that the beta participants used the same APK covered by the linked verification report, which documents 300 passing JVM tests, successful debug assembly, and lint results of 0 errors and 62 warnings.

### 4.5 Public-Release Blockers

The available evidence supports the following blockers:

1. Gaze selection and scrolling below the original 80% success targets.
2. Unintended actions above the permitted average of one per five-minute block.
3. No respondent reporting completion of both required messages.
4. A severe calibration/control failure reported by Participant 05.
5. A reported tutorial-progression failure without verified resolution.
6. Missing evidence connecting user results, regression tests, and telemetry to the same final build.
7. No additional standalone AI-model defect or measured ANR-rate violation has been independently established. However, the original crash-free-session and Firebase-session ANR criteria, controlled prediction usefulness/validity, visible-result latency, and zero stale-application/draft-loss/unintended-send requirements remain unverified. This is a release-evidence gap, not a claim that these thresholds were measured and failed (Sections 2.2 and 3).

---

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness by Area

| Area | Assessment |
|---|---|
| Core functionality | Major features exist, but selection, scrolling, and messaging do not meet the original workflow criteria in the available sample. |
| Onboarding | Installation/setup was reported by all five participants, but full independent B1 completion is not established. |
| Recovery | All five reported recovery/pause within the time limit. Assistance and external-group classification still require confirmation. |
| Usability | Calibration retries, small targets, posture sensitivity, and fatigue remain barriers. |
| Stability and performance | Automated evidence is available; final conclusions require actual session-level telemetry and crash-free reports. |
| AI quality | Section 3 finds gaze workflow results below the original targets; controlled prediction quality, visible latency and failure-safety acceptance remain unverified. Workflow success and questionnaire ratings are not standalone model-accuracy measurements. |
| Accessibility | Touch assistance and touch-only resume limit independent use for some intended users, even though touch recovery is permitted by B5. |
| Privacy and security | Data-flow controls are documented, but public-release disclosures, actual consent behavior, telemetry settings, and operational controls require verification. |
| Deployment | Final signing, version requirements, production configuration, installation, and upgrade behavior require release-artifact verification. |

The plan states that telemetry may be enabled by default and that online prediction processes the current draft when the panel is active. Therefore, historical references to an opt-in dialog must not be used as proof of current consent behavior.

The prediction relay documentation describes server-side provider-key storage and signed requests, while noting that installation proof is not app attestation and prediction-count limits were disabled by default. Public-release review should verify the actual configuration and appropriate abuse/cost controls.

References:

- [Telemetry documentation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/docs/telemetry.md)
- [Prediction relay documentation](https://github.com/snuhcs-course/swpp-2026-project-team-17/blob/378bba9/server/vercel/README.md)

### 5.2 Hypothetical Follow-up Plan

This plan describes future work rather than completed implementation. The original acceptance thresholds remain unchanged.

| Priority | Action | Reason | Verification |
|---|---|---|---|
| P1 | Improve gaze selection and scrolling reliability | Both are below the original 80% targets | Repeat B2–B3 with trial-level assistance records; verify at least 80% unassisted success for each and no more than one unintended action per five-minute block on average |
| P1 | Reproduce the corner-stuck cursor failure | Participant 05 reported severe calibration and control difficulty | Reproduce under recorded device, lighting, distance, and glasses conditions; verify target reachability and B2–B3 outcomes after the fix |
| P1 | Resolve tutorial progression failure | A blocked tutorial prevents full onboarding | Reproduce the failed step and verify at least 80% of external testers complete full B1 within 15 minutes without live assistance |
| P1 | Improve independent message composition and sending | No respondent reported both required messages | Verify at least 80% of external testers send both scripted messages within 12 minutes without touch after entering the conversation |
| P1 | Complete final-build stability and AI verification | Required release criteria remain unverified | Collect build-matched started-session outcomes and eligible Firebase session/ANR counts; verify crash-free sessions >=90% and the original ANR rate <1%, or explicitly report a non-equivalent relay measure. Run 10 synthetic Korean prompts three times with two raters: useful responses >=80%, valid responses >=95%, visible latency median <=5 s/p95 <=15 s, and zero stale applications, draft loss or prediction-triggered sends. Report usage and technical timing separately (Sections 2.2 and 3). |
| P2 | Clarify calibration progress and retry reasons | Users could not tell what remained or why retries were required | Repeat onboarding and collect retry counts, completion time, and comprehension feedback |
| P2 | Reduce posture burden and fatigue | Maintaining the calibrated angle and distance was difficult | Compare matched posture/distance conditions and fatigue ratings; label any new acceptance criteria as future additions |
| P2 | Validate navigation and recovery on target devices | Emulator direct actions do not establish real gaze usability | Execute the documented device cases and B5; verify the original 80% within-three-minutes criterion and record assistance separately |
| P2 | Evaluate an accessible resume option | Current explicit pause requires touch to resume | Test an intentional, reliable alternative with intended users or clearly document caregiver assistance requirements |
| Release prerequisite | Repair instrumentation tests and link all evidence to the release artifact | Existing coverage contains a known instrumentation gap | Produce applicable unit, integration, instrumentation, build, and lint results tied to the final commit/APK |
| Release prerequisite | Complete privacy and deployment review | Public distribution introduces disclosure and operational responsibilities | Verify actual data flow, pre-launch information, opt-out behavior, retention, signing, and production settings |
| Further evaluation | Broaden participant and device coverage | The current sample cannot establish general accessibility effectiveness | Confirm the planned external/in-class split and at least two phone models; include intended users where feasible |

Glasses-related evaluation should use controlled comparisons where appropriate. One participant’s failure must not be generalized to all users who wear glasses.

### 5.3 Final Conclusion

NoTouch shows implementation progress and some successful gaze-based interactions. The updated beta evidence nevertheless does not support general public release.

The original O2 criteria are not met in the available sample, and no respondent reported the two-message completion required by O3. O1 remains insufficiently evidenced, while O4’s recovery component is encouraging but its crash-free component remains unverified.

The recommended decision is therefore **No-Go for general public release**, with continued supervised evaluation after addressing the identified blockers. A future release decision should use the original criteria, an identified final build, separately reported participant groups, and complete telemetry and AI-quality evidence.

---
