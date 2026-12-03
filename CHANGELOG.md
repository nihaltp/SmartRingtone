# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.6.2] - 2026-12-03

### Fixed

- 80b0dbf  fix: add checks for keystore properties existence in signing configuration

### Style

- 7a0c3b0  style: fix ktlint violations in SettingsTab.kt

### Documentation

- 78746b4  docs: update README
- 7a19e12  docs: update README

### CI/CD

- a44d74d  ci: add CI workflow for building and testing Android app

### Maintenance

- 475b1b7  chore: add dependabot and mergify configuration files
- 4f23d44  chore: Refactor release prep into reusable helper
- 9ef11f9  chore: Add retries for GitHub release creation
- 82a8877  chore: bump org.mockito.kotlin:mockito-kotlin from 5.2.1 to 6.3.0
- fcbf8e3  chore: bump fastlane from 2.235.0 to 2.238.0
- 01b8095  chore: update README to include additional badges
- 624071d  chore: bump org.jetbrains.kotlinx:kotlinx-coroutines-android in /app
- 117e1ed  chore: bump org.mockito:mockito-core from 5.8.0 to 5.23.0 in /app
- 15d882a  chore: bump com.google.code.gson:gson from 2.10.1 to 2.14.0 in /app
- 75d0839  chore: add AboutLibraries plugin and integrate into SettingsTab
- 01d551c  chore: update ktlint hooks to use Gradle wrapper directly
- 178e5a9  chore: enhance CI workflow with setup, build, and validation jobs
- bfe85c1  chore: add release workflow and message template for APK distribution
- 21d3d47  chore: add 'Back' string resource for navigation
- 43d352e  chore: add aboutlibraries.json to .gitignore
- 50147b1  chore: update release preparation process and enhance GitHub release workflow
- da66584  chore: disable dynamic colors in screenshot mode for consistent screenshots

## [1.6.1] - 2026-07-05

### Refactor

- 69c6554  refactor: simplify ringtone reset logic in updateContactsRingtonesBasedOnScores

### Documentation

- 6b297f3  docs: update README to include download instructions and repository URL

## [1.6.0] - 2026-07-04

### Fixed

- b258a2d  fix: update notification dismissal logic in CallSyncHelper
- d89ec73  fix: clear existing call logs before adding new entries in ScreenshotTest

### Added

- 9101f4c  feat: add debug menu for managing custom ringtones and contacts
- 8f5c688  feat: add functionality to set ringtone based on contact score
- a5a6f81  feat: add sync functionality to CallLogsTab with loading indicator

### Refactor

- a18bd2a  refactor: remove ABI splits and version code mapping for APK outputs

### Maintenance

- 2bd6a56  chore: use html in fastlane files
- 33fc94a  chore: add repobeats to readme

## [1.5.1] - 2026-06-11

### Added

- 0c9a619  feat: add blocklist for avoiding ringtone change for specific contacts
- b690527  feat: sort blocklist to show blocked contacts first
- 4f1e591  feat: scan the blocked contact upon unblock

### Style

- 2f95aed  style: show cancel button on the right
- 12134a7  style: show cancel button on the right
- a92e650  style: remove bold for reset option
- d4eec37  style: show cancel button on the right
- 1657b7d  style: show bold for cancel button

## [1.5.0] - 2026-06-07

### Added

- 4f1e591  feat: scan the blocked contact upon unblock
- b690527  feat: sort blocklist to show blocked contacts first
- 0c9a619  feat: add blocklist for avoiding ringtone change for specific contacts

## [1.4.0] - 2026-06-06

### Added

- ced81d0  feat: WorkManager Background Sync Integration
- d41867b  feat: add dynamic colors support

### Maintenance

- 6ce08b8  chore: delete app after screenshot is taken
- 9545881  chore: update screenshot file to capture call log tab

## [1.3.0] - 2026-06-06

### Added

- b91578c  feat: enable/disable call log tab without enabling logging
- f8178e6  feat: allow custom score additions
- 514879e  feat: add rescan option for contacts
- 46d3baa  feat: add rescan call logs function
- 2a15ba1  feat: add notification for call log sync
- af66e86  feat: seprate file for debug settings export/import
- d514e05  feat: add download source to settings and issue reports

### Style

- 466c308  style: show header panel only on ringtones tab

### Refactor

- 8a197f7  refactor: change log process direction to make it faster

### Documentation

- 2d0d736  docs: update README.md

### Maintenance

- ef37ed6  chore: updates for screenshot taking

## [1.2.0] - 2026-06-06

### Added

- 6e39f4a  feat: add blank ringtone feature
- 7628a7c  feat: add settings import/export
- 36ab414  feat: add pause function

### Maintenance

- fd8d8ef  chore: update fastfile to not use version bump commits

## [1.1.2] - 2026-06-06

### Fixed

- 957dcfa  fix: resolve MediaPlayer setDataSource status=0x80000000 error
- 9987b30  fix: add RingtoneManager fallback for preview playback
- f18f71b  fix: prevent R8 from stripping generic signatures of Gson TypeToken

### Added

- 658b6af  feat: add fallback default ringtone setting and fix ringtone restoration
- 0226213  feat: add confirmation for removing ringtones
- 15f3671  feat: add close buton to log view
- b7e07c2  feat: scan whole call log on first time install

### Style

- 4381559  style: add install source to app info card
- d9930a3  style: update AppInfo card

### Refactor

- 701e093  refactor: update github issue report

### Maintenance

- 83a8f85  chore: bump version to v1.1.1

### Other

- b5e808a  update changelog files using fastfile
- 26209c0  enable resource shrinking
- f10b095  add .editorconfig

## [1.1.1] - 2026-06-05

Commits included in this release:

- 0226213  feat: add confirmation for removing ringtones
- 15f3671  feat: add close buton to log view
- b7e07c2  feat: scan whole call log on first time install

## [1.1.0] - 2026-06-04

Commits included in this release:

- f74b572  fix: release not working due to r8 minification
- 1b014a0  feat: add light theme
- f266656  style(settings): move github card below licences

## [1.0.0] - 2026-06-04

Initial release of Smart Ringtone.

- **Call-Score Escalation**: Automatically adjusts contacts' custom ringtones based on calling habits (missed calls add `+1`, rejected calls add `+2`, answered/outgoing calls reset back to `0`).
- **Ringtone Sequence Customizer**: Add, delete, reorder, and preview custom audio files from the device.
- **Contact Manager & Sorting**: Sort contacts by Name or Call Score (ascending/descending), with a search bar that supports space-separated queries.
- **Privacy/Screenshot Mode**: Setup mock contact profiles (names/numbers) in settings to safely capture clean screenshots.
- **Logging & Diagnostics**: Local diagnostic logging toggle with a built-in log viewer and quick clipboard copies for troubleshooting.
- **Background Call Sync**: Reliable background tracking of incoming and outgoing calls to dynamically manage ringtone scoring.
- **Adaptive Launcher Icon**: Optimized monochrome and adaptive icon configs to support themed launchers (including Oppo/ColorOS dark/grey themes).
- **Batch Progress Notification**: Background notification showing real-time percentage progress during bulk contact updates.
