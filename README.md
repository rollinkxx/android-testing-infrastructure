# Android Testing Infrastructure

Reusable GitHub Actions workflow that builds an Android project, runs unit tests and lint, then boots a **KVM-accelerated x86_64 emulator** on a GitHub-hosted runner to install the app, launch it, run the instrumented suite and upload the evidence.

No self-hosted runner, no physical device, no Firebase Test Lab, no paid service.

## Requirements

- The calling repository must be able to reach this one. Public repositories can call a public reusable workflow with no extra configuration.
- The project must have a Gradle wrapper (`gradlew`) at the working directory.
- `ubuntu-24.04` GitHub-hosted runners expose `/dev/kvm`; the workflow verifies it and fails loudly when it is missing instead of silently skipping tests.

## Usage

```yaml
name: Android tests

on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  android:
    permissions:
      contents: read
      checks: write # Required for the GitHub test check created by dorny/test-reporter
      security-events: write # Required for zizmor SARIF results in the Security tab
    uses: rollinkxx/android-testing-infrastructure/.github/workflows/android-test.yml@54bb39206a6302fbcbef5853c4ae7b0f1c819b4d
    with:
      api-level: 35
      app-package: com.example.app
      launch-activity: .MainActivity
      apk-path: app/build/outputs/apk/debug/app-debug.apk
```

The usage example pins the tested infrastructure revision to a full commit SHA. Keep using a full commit SHA in consuming repositories; do not switch to `@main` or an unverified mutable tag.

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `java-version` | `21` | JDK used by Gradle |
| `api-level` | `35` | Emulator API level |
| `target` | `google_apis` | System image target |
| `arch` | `x86_64` | System image architecture |
| `working-directory` | `.` | Directory containing `gradlew` |
| `gradle-args` | `--no-daemon --stacktrace` | Appended to every Gradle call |
| `build-tasks` | `:app:assembleDebug` | Build step tasks |
| `unit-test-tasks` | `:app:testDebugUnitTest` | Unit test tasks |
| `lint-tasks` | `:app:lintDebug` | Lint tasks |
| `instrumented-tasks` | `:app:connectedDebugAndroidTest` | Instrumented tasks, run inside the emulator |
| `instrumented-args` | empty | Extra arguments for the instrumented call |
| `app-package` | empty | `applicationId`; enables install check, launch and screenshot pull. When empty it is read from the APK with `aapt2`, which also covers debug `applicationIdSuffix` |
| `launch-activity` | empty | Activity to launch. When empty it is read from the APK (`launchable-activity`), which is the only correct value when `applicationIdSuffix` is in play |
| `apk-path` | `app/build/outputs/apk/debug/app-debug.apk` | APK uploaded as an artifact |
| `run-unit-tests` | `true` | Toggle the unit test step |
| `run-lint` | `true` | Toggle the lint step |
| `run-instrumented` | `true` | Toggle the emulator job |
| `run-dependency-review` | `true` | Run Dependency Review on pull requests. Requires GitHub Dependency Graph to be enabled in repository settings. |
| `run-workflow-lint` | `true` | Run actionlint on caller GitHub Actions workflow syntax; also runs for fork-origin pull requests. |
| `run-workflow-security-scan` | `true` | Run zizmor security analysis and publish SARIF. Requires `security-events: write` and a public repository or GitHub Advanced Security. Skipped for fork-origin pull requests. |
| `skip-missing-tasks` | `true` | Skip tasks the project does not define instead of failing. If *every* requested task is skipped the job fails, so a wrong task name can never produce a green run |
| `timeout-minutes` | `60` | Job timeout |
| `artifact-retention-days` | `14` | Artifact retention |
| `artifact-prefix` | `android` | Artifact name prefix |

Every task input accepts a space separated list, so a multi-module project can pass `:app:testDebugUnitTest :core:testDebugUnitTest`.

## Secrets

| Secret | Required | Purpose |
|---|---|---|
| `OH_TEST_TOKEN` | no | Written to `/data/local/tmp/oh-token` on the emulator for end-to-end tests. Never passed as an instrumentation argument, so it cannot leak into the UTP log artifact. |

Pass it only when the project needs it:

```yaml
jobs:
  android:
    uses: rollinkxx/android-testing-infrastructure/.github/workflows/android-test.yml@main
    secrets:
      OH_TEST_TOKEN: ${{ secrets.OH_TEST_TOKEN }}
```

## Test reporting and security scans

The reusable workflow also runs reporting, supply-chain and workflow-security checks:

- **Test Reporter** (`dorny/test-reporter`) reads Gradle JUnit XML from unit and instrumented test result directories and publishes a GitHub Check plus an Actions summary. It runs even when an earlier test step fails, but it does not replace Gradle's test exit status. Empty reports are tolerated when a project intentionally disables a test suite. For this check to be created, the caller job must grant `checks: write` as shown in the usage example. For pull requests from forks, the reporter is skipped because GitHub provides a read-only token.
- **MobSFScan** statically analyzes Android source code, including Java, Kotlin, manifests and Android XML. It produces a SARIF report in the artifact named `<artifact-prefix>-mobsfscan-report`. The scan currently uses `--no-fail`: findings are surfaced for review but do not block a build until a baseline and severity policy have been agreed.
- **Dependency Review** runs for `pull_request` events and checks newly introduced dependency vulnerabilities. The current threshold blocks high and critical findings; lower severities remain visible in the action's report. GitHub Dependency Review is available on public repositories and on private repositories with a GitHub Advanced Security license.
- **Gradle Wrapper Validation** checks every `gradle-wrapper.jar` against Gradle's published checksums before executing the build. It fails early if a wrapper JAR is unknown or modified. Snapshot wrappers must be explicitly allowed; old wrapper JARs generated by Gradle 3.3–4.0 may be unverifiable and should be investigated rather than blindly allow-listed.
- **actionlint** validates caller workflow syntax, expressions, contexts, and common GitHub Actions configuration mistakes. The action is pinned to v2.3.0 and the actionlint binary to v1.7.12. It runs as a blocking lint check, with ShellCheck and Pyflakes integrations disabled so this check stays focused on workflow files.
  Repositories that use custom self-hosted runner labels must declare them in `.github/actionlint.yaml` under `self-hosted-runner.labels`; this keeps the check strict without falsely rejecting an intentional runner such as `android-device`.
- **zizmor** audits the caller repository's `.github/workflows/` files for unsafe GitHub Actions patterns, then uploads SARIF to the repository Security tab. Findings are surfaced for triage and do not, by default, make the job fail; the action itself can still fail on an execution or upload error. Its job is skipped for fork-origin pull requests because their token cannot publish SARIF. The caller job must grant `security-events: write`; private repositories need GitHub Advanced Security for code scanning.

MobSFScan is source-code SAST; it does not perform a dynamic test of the installed APK. The emulator and instrumented-test job remains the separate runtime verification stage.

**Known limitation (MobSFScan 1.2.0):** its Android Manifest parser reads `targetSdkVersion` from a source `<uses-sdk>` element and does not resolve the Gradle `targetSdk` setting. Android Gradle projects commonly omit `<uses-sdk>` from the source Manifest, so MobSFScan may assume API 26 and report StrandHogg task-hijacking findings even when the built app targets API 29 or later. Verify these findings against the project's Gradle configuration and the merged/built Manifest before treating them as vulnerabilities. Do not add a source `<uses-sdk>` element solely to suppress the warning.
## Artifacts

One artifact per run, named `<artifact-prefix>-android-test`:

- `artifacts/screenshots/` - boot screenshot plus any PNG the app or tests write to its external or internal files directory
- `artifacts/logcat.txt` - full logcat captured after the run
- `kvm-probe.txt` - runner, `/dev/kvm` permissions, CPU virtualization flags, kernel modules
- every `build/outputs/apk/**/*.apk` the build produced, including debug variants with a custom name
- `build/reports/androidTests`, `build/outputs/androidTest-results`, `build/reports/tests`, `build/test-results`, `build/reports/lint-results*`

## What the workflow does

1. Runs Dependency Review on pull requests, checking newly introduced vulnerabilities.
2. Runs actionlint on the caller repository's workflow syntax (including fork-origin pull requests), then runs zizmor and publishes SARIF to the Security tab when the token can write security results.
3. Runs MobSFScan in a separate job and uploads its SARIF source-analysis report.
4. Checks out the caller repository, validates Gradle Wrapper integrity, sets up the requested JDK and runs build, unit tests and lint on the host.
5. Applies the official KVM udev rule and verifies `/dev/kvm` is readable and writable. Fails the test job when it is not.
6. Boots the emulator with hardware acceleration (`-no-snapshot`, so every run starts from a clean AVD), runs the instrumented tasks with `leaveApksInstalledAfterRun=true` so the app survives the run, then launches the activity and captures screenshots and logcat.
7. Publishes the unit/instrumented JUnit results as a GitHub Check where token permissions allow.
8. Uploads test evidence and the APK even when a test step fails.

## Notes

- "UI test" in Android means instrumented Compose/Espresso tests; they run in step 5. There is no separate UI test step.
- The emulator step runs each line of its script separately in a fresh `sh -c`, so variables do not survive between lines and multi-line constructs (`while ... done`, `if ... fi` across lines) break. State that must persist is written to a file; the instrumented exit code goes to `/tmp/instrumented-rc`. Shell options such as `set -x` have no effect across lines.
- `working-directory` is forwarded to the emulator action: `defaults.run.working-directory` does not apply to `uses:` steps.
- A project that runs zero instrumented tests still reports success. Check the test XML in the artifact for `tests="0"`; a missing `testInstrumentationRunner` in `defaultConfig` is the usual cause.
- Free tier: public repositories get unlimited GitHub-hosted minutes; private repositories consume the plan quota.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `::error::/dev/kvm is missing` | Runner without KVM, or a self-hosted runner | Use `ubuntu-24.04` GitHub-hosted |
| `Starting 0 tests` | No `testInstrumentationRunner` in `defaultConfig` | Add `androidx.test.runner.AndroidJUnitRunner` |
| `No compose hierarchies found` | A system dialog (permission) took the window | Grant the permission with `GrantPermissionRule` |
| Screenshots missing | App uninstalled after the run, or files written outside the app sandbox | Write to `filesDir`/`getExternalFilesDir`, keep the app installed |
| `task ... is not defined` | Wrong task name for the project | Set `skip-missing-tasks: false` to fail instead of skipping, then fix the input |

## Marketplace action selection

The workflow uses full commit-SHA pins for third-party Actions. The current additions are:

- `gradle/actions/wrapper-validation` v6.4.1: Gradle-published wrapper JAR checksum validation. It does not require additional secrets or write permissions.
- `raven-actions/actionlint` v2.3.0 (actionlint CLI v1.7.12): blocks malformed or invalid GitHub Actions workflows. SHA pin: `b2c081142d48083ced1b35912160cab58b91b816`.
- `zizmorcore/zizmor-action` v0.9.2 (zizmor CLI v1.33.1): GitHub Actions workflow security analysis. SHA pin: `1b4550e929643b8b26a62303c6bd64814271a4f1`. It requires `security-events: write` from the calling job to publish SARIF.

We keep `actions/setup-java`'s Gradle cache because the current workflow already uses it; switching to `setup-gradle` is not necessary for wrapper validation. The default enhanced cache in `gradle/actions/setup-gradle@v6` is subject to separate Terms of Use, although Gradle also provides the fully open-source `cache-provider: basic`. If we migrate later, use one Gradle User Home cache mechanism only, not both.

The following candidates are intentionally not part of the blocking reusable PR workflow:

- **Gradle Dependency Submission** can populate GitHub's transitive Gradle dependency graph for Dependabot alerts and the repository's Dependency Graph view. It needs `contents: write`, so it should be a separate `push`-to-default-branch workflow with that permission scoped only to its own job, not added to the read-only PR test job.
- **Firebase Test Lab** needs a Google Cloud project, service-account credentials and result storage; cloud-device usage may incur charges. It is a later option for a dedicated physical-device test matrix.
- **Maestro** is a useful additional UI layer when a project adds version-controlled `.maestro/` flows; it is not a replacement for existing Espresso/Compose instrumented tests. Maestro Cloud's GitHub integration requires a paid plan and API key.
- **JaCoCo reporting** should be enabled per project once that project produces a stable coverage XML report.
- **OpenSSF Scorecard** is better suited to a separate weekly/default-branch repository supply-chain scan; its publishing mode needs `id-token: write` and is not a per-PR Android runtime test.

