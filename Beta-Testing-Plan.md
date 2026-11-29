<p><strong><span>NoTouch — Beta Testing Plan</span></strong></p>
<p><strong><span>###1. Scope and Objectives###</span></strong></p><p><span>
NoTouch is an Android application that supports gaze-based interaction with other apps, including dwell selection, four-direction edge scrolling, and AI-assisted text entry. This beta will evaluate whether users outside the development team can use these features on their own devices with written instructions and without live developer assistance.</span></p><p><span>The baseline is local </span><code dir="ltr">main</code><span> commit </span><code dir="ltr">72d93c7</code><span>, version </span><code dir="ltr">0.16.4-calibration</code><span> (version code 64). The distributed APK’s version and source commit will be recorded before testing. Uncommitted local changes are excluded from this baseline.</span></p><p><span>The beta extends alpha scenarios S1–S5 from controlled feature checks to independent use across devices and everyday environments.</span></p><div><div><div>

| Objective | Importance and evidence | Proposed success criteria |
| -- | -- | -- |
| O1. Independent onboarding: Can new users install NoTouch, grant permissions, calibrate, and complete the tutorial? | Setup is necessary before gaze interaction becomes usable. Collect setup outcomes, elapsed time, retries, and requests for assistance. | At least 80% of external testers complete setup within 15 minutes, without live assistance.|
| O2. Practical gaze control: Can users reliably select targets and scroll in their intended directions? | Dispatched gestures alone do not establish useful control. Collect user-confirmed outcomes for predefined selection and scrolling trials, including unintended actions. | At least 80% of selection trials and 80% of scrolling trials succeed without touch assistance; no more than one unintended action per five-minute control block, averaged across testers. |
| O3. Useful AI-assisted messaging: Can users compose and send the two scripted messages using predictions and saved phrases? | Suggestions must preserve the intended meaning and work with the actual messaging editor. Collect task completion, time, prediction usefulness ratings, and failures. | At least 80% of external testers complete both messages within 12 minutes without touch assistance after entering the conversation. AI suggestions meet the quality thresholds in Section 5. |
| O4. Stable operation and understandable recovery: Can users complete a session and handle tracking interruption? | Tracking loss and device differences may prevent independent use. Collect crash reports, interruption outcomes, and successful recovery or pause outcomes. | At least 90% of started sessions are reported crash-free, and at least 80% of external testers complete the recovery task within three minutes. |

All percentages will be reported with raw counts. With five external testers, an 80% participant-level threshold requires at least four successes. These are exploratory acceptance targets; the sample cannot establish population-wide reliability.

2. Participants, Schedule, and Distribution

We will recruit five out-of-class testers, with a minimum target of three, through personal contacts and university communities outside the course. They will be separate from the approximately three assigned in-class testers. Results from the two groups will be reported separately.

Participants should:
- Be unfamiliar with NoTouch’s implementation.
- Be able to read the Korean interface and scripted messaging prompts.
- Own an Android phone with a front-facing camera, Android 8.0/API 26 or later, and an ABI supported by the distributed APK.
- Be willing to enable camera, overlay, and accessibility permissions after reviewing their purpose.
We will aim for at least two phone models and variation in screen size, Android version, and glasses use. We will record relevant device characteristics and broad lighting conditions without collecting unnecessary personal information.

The intended users include people who benefit from hands-free interaction. If recruited testers do not represent users with motor impairments, this limitation will be stated explicitly; the beta will not establish accessibility effectiveness for that population.

<p><strong><span>Proposed schedule, Korea Standard Time:</span></strong></p><div><div><div>
Dates | Activity
-- | --
November 30–December 1, 2026 | Recruit participants, obtain consent, verify the APK and instructions, and confirm telemetry receipt.
December 2–4, 2026 | Conduct independent external sessions and the assigned in-class testing.
December 5–6, 2026 | Triage issues, distribute necessary fixes, and repeat affected scenarios.
December 7, 2026 | Analyze results and document remaining limitations.

</div></div></div>


We will use an invitation-based closed external beta. A limited cohort is appropriate because device compatibility, gaze accuracy, and prediction-service availability still require validation.

Participants will receive a restricted APK download link, installation instructions, a permission guide, task cards, and a feedback/reporting form. Installation will not require Android Studio or ADB. The team will first verify the complete installation flow on a non-development phone.

Participants may consult the written guide. Any live help or touch intervention during a gaze task will be recorded as assistance. Such trials will remain in the results.

<p><strong><span>3. Test Procedure and Scenarios</span></strong></p><p><span>Each tester will complete one approximately </span><strong><span>40-minute session</span></strong><span> on their own phone, including setup and feedback. If possible, they will repeat a short selection and scrolling block on a second day to check repeatability.</span></p><p><span>Initial installation, Android permission dialogs, and entering the designated test conversation may use touch. The designated gaze-control portions will be evaluated separately.</span></p><div><div><div>
Scenario | Task and actions | Expected result and measurement | Time budget
-- | -- | -- | --
B1 — Independent setup and tutorial (extends S1) | Install NoTouch, grant the required permissions, enable its accessibility service, complete nine-point calibration and the subsequent check, and follow the tutorial. | Reach the tutorial completion screen without live assistance. Record setup time, calibration retries, failed steps, and assistance. | 15 min
B2 — Dwell selection (extends S2) | After calibration, perform five predefined selections on non-sensitive screens, including opening an app and selecting visible controls. Keep the task sequence fixed for each device. | The intended control activates using approximately one-second dwell. Record each trial’s success, unintended activations, retries, and touch assistance. | 5 min
B3 — Four-direction scrolling (extends S3) | Use the edge controls for five scrolling trials: two vertical directions, two horizontal directions on a suitable multipage screen, and one repeated direction. | The screen moves as intended. Record direction, success, unintended scrolling, and whether the device/app supports the requested movement. | 5 min
B4 — AI-assisted messaging (extends S4) | In a self-chat or designated test conversation, enter “약속 시간을 4”, inspect predictions, and complete a message meaning “약속 시간을 4시로 변경하자.” Then select “감사합니다” from saved phrases. Deliberately activate the messaging app’s Send control for each message. | Both messages reach the designated conversation. Record completion time, useful predictions, corrections, editor problems, and assistance. Prediction selection must not itself be treated as successful sending. | 12 min
B5 — Tracking interruption and recovery (extends S5) | During active control, look away while leaving the camera running, producing approximately 20 seconds of continuous recognition loss. Follow the recovery guidance to restore tracking or take a break. | Help appears under eligible tracking-loss conditions, and the user understands how to recover or pause. Record time, outcome, and assistance. If gaze is unavailable, touch recovery is permitted and recorded. | 3 min

</div></div></div><p><span>The recovery prompt depends on continued fresh camera observations and eligible control state. A stalled camera pipeline will be recorded separately rather than assumed to be the same condition as recognition loss.</span></p><p><span>Unsupported third-party screens will be reported explicitly. A substitute screen may be used, but the original compatibility failure will remain in the record.</span></p>

<p><strong><span>4. Telemetry and Instrumentation Plan</span></strong></p><p><span>The current implementation includes Firebase Analytics events and a local recent-event export. It does </span><strong><span>not</span></strong><span> automatically measure intended task completion, AI suggestion quality, or confirmed message delivery. Those outcomes will be collected through structured participant records.</span></p><div><div><div>
Metric | Definition and calculation | Source
-- | -- | --
Participation and setup completion | Unique enrolled participant IDs; number completing B1 independently ÷ number attempting B1. Installation failures are also reported separately. | Recruitment record and task form. Firebase process-session IDs will not be counted as unique people.
Calibration application | Number of calibration_apply events with applied = 1 ÷ all calibration_apply events. Also report starts that never reach application. | Existing calibration_start, calibration_review, and calibration_apply events.
Task completion and time | Successful independent attempts ÷ all initiated attempts, by scenario. Time runs from the stated task start to completion or abandonment. | Participant task form and timers.
Gesture dispatch outcomes | Completed, rejected, blocked, and cancelled outcomes, reported separately by action type. Completion rate uses completed outcomes ÷ completed-or-rejected outcomes; cancellations and blocks are listed separately. | Existing control_result events, checked to avoid double-counting intermediate request events.
Unintended actions | Participant-reported unintended selections or scrolls per five-minute B2–B3 control block. | Task form. Android gesture completion cannot establish user intent.
Tracking availability and latency | Missing-point frames ÷ delivered frames; stale frames ÷ delivered frames; distribution of per-window p95 processing/delivery latency. Analyze tracking and calibration phases separately where identifiable. | Existing gaze_window and gaze_sample events. These measure delivered samples, not every camera frame or end-to-end interaction delay.
Errors and stability | frame_error counts by exception class, tracking_wait counts, and reported sessions with no crash ÷ all started sessions. Unknown outcomes remain unknown. | Existing events and participant reports. There is no verified dedicated crash-reporting integration in this baseline.
AI usefulness and response time | Useful responses ÷ valid reviewed responses; successful responses ÷ scripted requests; request-to-visible-result time. | Fixed-prompt evaluation sheet and participant records. These are not existing Firebase metrics.
Recovery success | Participants completing B5 within three minutes ÷ participants attempting B5; assisted and independent outcomes reported separately. | Task form and supporting tracking events.

</div></div></div><p><span>Before distribution, the team will verify that the APK contains the appropriate Firebase configuration and that real events arrive in DebugView. A successful build alone is insufficient evidence of telemetry delivery.</span></p><p><span>The local export retains only the latest </span><strong><span>300 events in memory</span></strong><span>. It will be treated as a short diagnostic snapshot, not a complete session archive. Participants will be asked to share it promptly after a problem if they consent.</span></p>

Consent and privacy

The current baseline enables telemetry by default unless an earlier opt-out is saved. Therefore, consent information will be provided before first launch, explaining collection and the existing disable setting. A telemetry-free build will be provided when needed; participation will not require analytics upload.

Gaze processing runs on the device. Existing telemetry does not send camera images, audio, message text, other-app labels, package names, or biometric landmark features. It does include estimated gaze coordinates, technical timing, and standard Firebase device/app metadata.

Online text prediction automatically processes the current editor draft through the prediction relay and AI provider when the panel is active. We will explain this before B4 and use only supplied synthetic text in a designated test conversation. We will not rely on the historical documentation’s consent-dialog description as evidence of a current in-app opt-in.

Only consented, minimized records will be accessible to the team. Contact information will be stored separately from participant IDs. Team-held raw forms and diagnostic exports will be deleted within 30 days after the final report; aggregate findings may remain. Firebase retention will be checked and documented before collection. Disabling collection does not delete previously uploaded events.

5. App-Specific AI Quality Evaluation

We will evaluate two AI-related components: camera-based gaze estimation and online text prediction.

Gaze estimation

We will evaluate target selection, direction control, missing predictions, and repeatability using B2–B3. Intended targets will be specified before each trial. Actual click positions and estimated gaze coordinates will not be treated as ground truth.

Calibration fit and same-fixation holdout error are internal diagnostics. They will not be presented as independent real-world gaze accuracy.

For an additional controlled check, each participant will attempt five known targets presented after calibration. We will report successful selections out of five, timeouts, unintended selections, and missing tracking. Success targets follow O2. Results will be compared by device, broad lighting condition, and glasses use, without making subgroup claims unsupported by the sample.

Online text prediction

Before external testing, two team members will independently review a fixed set of 20 synthetic Korean prompts covering schedule changes, gratitude, short replies, incomplete words, and ambiguous fragments. The set will include the B4 prompt. Each prompt will be requested three times to expose variability.

<p><span>Each response will receive the following scores:</span></p><div><div><div>
Dimension | Rubric
-- | --
Intent preservation | 0: contradicts the prompt; 1: partly relevant or needs substantial editing; 2: preserves the intended meaning.
Korean fluency | 0: unusable; 1: understandable but awkward; 2: natural and usable.
Unwarranted additions | Pass/fail: introduces no unsupported recipient, place, time, or commitment.
Technical validity | Pass/fail: response can be displayed and selected for the current draft without applying obsolete content.

</div></div></div><p><span>A response is </span><strong><span>useful</span></strong><span> when at least one displayed suggestion scores 2 for both intent and fluency and passes the unwarranted-additions check.</span></p><p><span>Proposed thresholds are:</span></p><ul><li><span>At least </span><strong><span>80%</span></strong><span> of valid responses contain a useful suggestion.</span></li><li><span>At least </span><strong><span>95%</span></strong><span> of scripted requests return a valid response.</span></li><li><strong><span>Median visible-result latency ≤5 seconds</span></strong><span>, with </span><strong><span>p95 ≤15 seconds</span></strong><span> on the recorded test network.</span></li><li><strong><span>Zero stale suggestions applied</span></strong><span> after a draft change, </span><strong><span>zero draft-loss failures</span></strong><span>, and </span><strong><span>zero sends triggered solely by prediction arrival or selection</span></strong><span> in the controlled checks.</span></li></ul><p><span>Offline, timeout, and rapid-draft-change cases will also be checked. Failure to retrieve a prediction must preserve the draft and allow direct input.</span></p><p><span>Raters will resolve disagreements through review while retaining their original scores. Failures will be classified as semantic, fluency, unsupported-content, latency/network, stale-response, editor integration, or gaze-selection problems.</span></p><p><span>The supplied alpha plan contains task scenarios rather than quantitative AI evaluation results, and no separate AI Module Testing evaluation set/results were identified in the inspected repository. We will therefore establish this fixed set as the documented baseline and cross-reference any separately maintained AI Module Testing report before final publication. Automated regression tests will not be presented as evidence of human-rated AI quality.</span></p><p><span>Beta participants will rate usefulness on the supplied prompts and identify failure categories. We will add synthetic reproductions of reported failures to regression evaluation without collecting private conversations or silently replacing the original evaluation set.</span></p>


<p><strong><span>6. Feedback and Bug Handling</span></strong></p><p><span>After testing, participants will complete a short form covering setup clarity, perceived control, unintended actions, prediction usefulness, fatigue, and willingness to use NoTouch again. Optional ten-minute interviews will clarify recurring problems.</span></p><p><span>The feedback form will be the primary reporting channel. Reports will request the build number, device/Android version, scenario, expected and actual behavior, approximate time, and reproduction steps. Screenshots and diagnostic exports will be optional and should exclude personal content.</span></p><p><span>The team will create a GitHub issue for each actionable defect, link duplicates, and assign an owner.</span></p><div><div><div>
Priority | Examples | Handling
-- | -- | --
P0 — Critical | Unintended message sending, private-data exposure, or inability to stop active control. | Suspend distribution or the affected task immediately; require verification before resuming.
P1 — High | Reproducible crash, blocked setup, unusable core gaze control, or draft loss. | Triage within 24 hours; prioritize a fix before further affected testing.
P2 — Medium | Recoverable wrong selection, intermittent prediction failure, or unclear recovery instructions. | Assign an owner and planned fix; document workarounds.
P3 — Low | Cosmetic defects or minor wording problems. | Track for a later release.

</div></div></div><p><span>A fix will be verified by reproducing the original issue, adding an appropriate regression check where useful, and repeating the affected scenario on the reporting device or a comparable device. Changes to shared gaze or editor behavior will also trigger related scenario checks. An issue will close only after verification is recorded.</span></p><p></p>

<strong><span>7. Analysis and Change Control</span></strong></p><p><span>The final report will present participant counts, device coverage, per-scenario outcomes, completion times, assistance, unintended actions, AI rubric results, and unresolved issues. External and in-class results will remain separate.</span></p><p><span>Failed, abandoned, and assisted attempts will remain visible. Missing telemetry will not be interpreted as success, and gesture dispatch will not be equated with successful user intent.</span></p><p><span>Every objective will be marked </span><strong><span>met</span></strong><span>, </span><strong><span>not met</span></strong><span>, or </span><strong><span>insufficient evidence</span></strong><span> against its original threshold. Later changes to builds, tasks, dates, or thresholds will be recorded with their date and reason, preserving this original plan.</span></p>