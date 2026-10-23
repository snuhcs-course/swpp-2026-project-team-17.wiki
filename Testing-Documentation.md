# Project: NoTouch
## Table of Contents
* [1. Test Responsibility & Schedule](Testing-Documentation#1-test-responsibility--schedule)
* [2. Unit Testing and Integration Testing](Testing-Documentation#2-unit-testing-and-integration-testing)
* [3. AI Module Testing](Testing-Documentation#3-ai-module-testing)
* [4. Acceptance Testing](Testing-Documentation#4-acceptance-testing)
* [5. Alpha & Beta Testing](Testing-Documentation#5-alpha--beta-testing)

# 1. Test Responsibility & Schedule
## Responsibility and Schedule
Proposed policy for team approval: The author of a feature writes and maintains its tests in the same change. A reviewer checks the tests along with the implementation. Before a change is merged, run the applicable Android unit tests, Python analyzer tests, and Android lint checks.

| Iteration | Component / Test Area | Responsible Member | Responsibility |
|---|---|---|---|
|  | Android gaze pipeline and evaluation logging | To be assigned by the team | Before merging changes to this component |
| | Python gaze-evaluation analyzer | To be assigned by the team | Before merging changes to the analyzer |
| | Test review and merge checks | To be assigned by the team | During review of each change |

# 2. Unit Testing and Integration Testing
### Plan

#### Frameworks

| Component | Framework |
|---|---|
| Android Kotlin logic | JUnit-based JVM unit tests via Gradle |
| Python analyzer | Python standard-library `unittest` |

No mocking library or code-coverage tool was recorded for these tests.

#### Scope

The Android unit tests cover gaze math, evaluation protocol and state, geometry mapping, and evaluation logging.

The Python tests cover session parsing and validation, metric calculations, report generation, and output handling.

The current suite does not include Android instrumentation or end-to-end tests for Activity lifecycle behavior, CameraX/MediaPipe processing, accessibility gestures, or device-specific camera behavior. Code coverage has not been measured, and coverage targets have not yet been set.

#### Commands and Environment

**Windows PowerShell, with JDK 23 at `C:\Java\jdk-23`:**

```powershell
$env:JAVA_HOME = 'C:\Java\jdk-23'
.\gradlew.bat :app:testDebugUnitTest :app:lintDebug
Python analyzer tests, run with Python 3.14.6:
python -I -B -m unittest discover -s tools/gaze_eval -v
```
### Results | 2026-10-23
The following checks were recorded for commit `ee91bb28b79ad76cb6ec3e3bc83fee3f38a9599c`.
| Check | Result | Notes |
|---|---|---|
| Android JVM unit tests | 26 passed; 0 failures | Gradle reported `BUILD SUCCESSFUL`. At final review, Gradle reused outputs from an earlier successful run because the Android sources were unchanged. |
| Python analyzer tests | 37 passed; 0 failures | Run with the command listed in the test plan. |
| Android lint | 0 errors; 13 warnings | No lint errors were reported. |
| Code coverage | Not measured | No coverage target, coverage report, or coverage screenshot is available yet. |

# 3. AI Module Testing
Not Available—Section will be added in Iteration 3 as instructed.
# 4. Acceptance Testing
Not Available—Section will be added in Iteration 3 as instructed.
# 5. Alpha & Beta Testing
Not Available—Section will be added in Iteration 5 as instructed.

