# Changelog

All notable changes to this project are documented in this file.

## 2026-12-29

- Raised Dart SDK constraint to ^3.14.4 and refreshed Pub dependencies (`dart pub upgrade --major-versions`); notable majors include `cupertino_icons` ^2.0.0 where applicable.
- Regenerated or synced README **Stack** tables with `pubspec.yaml` and Android/iOS toolchain (Gradle, AGP, Kotlin, **NDK**, **compileSdk / targetSdk**, JVM).
- Normalized `test/` formatting (extra blank lines removed, `dart format test/`).
- Commit: :arrow_up: Updated Flutter SDK and synced README stack tables.

## 2026-12-13

- Aligned root `.gitignore` with the Flutter `test_version` baseline (`/coverage/`, `.widget_preview/`, and current Flutter/Dart ignore rules).
- Commit: :memo: Aligned .gitignore with Flutter test_version baseline.

- Removed obsolete `build_runner` step from the README coverage section (mocks no longer use code generation).
- Commit: :memo: Updated README coverage instructions after Mocktail migration.

## 2026-12-12

- Aligned with Flutter 3.50 stable / Dart ^3.14.3 (test_version baseline); JDK 25 unchanged.
- Added minimal smoke_test.dart so `flutter test` succeeds on CI.
- Commit: :arrow_up: Align build toolchain and dependencies with Flutter 3.14 baseline.
  - Bumped Gradle Wrapper to 9.9.4; upgraded Pub dependencies (including material_ui ^1.13.0).
- Commit: :wrench: Updated Android build configuration.
  - Use flutter.compileSdkVersion and flutter.ndkVersion in app build.gradle.kts (AGP 9.3.1, Kotlin 2.4.20).



## 2026-11-22

- Linux CI E2E runs under xvfb-run for headless GitHub Actions runners.

- Commit: Added Linux E2E integration tests, CI workflow, and refreshed web/linux platforms.
  - Added integration_test, GitHub Actions Linux E2E step, and regenerated web/linux host folders.

## 2026-11-14

- Commit: Updated toolchain to Dart SDK ^3.14.0, Gradle 9.5.0, Android Gradle Plugin 9.3.1 and Kotlin 2.4.20.
  - Migrated Material imports to material_ui and upgraded dependencies to their latest major versions.

## 2026-11-01

- Commit: Updated Dart SDK to ^3.13.7 and documented Gradle 9.3.1.
  - Aligned the Dart SDK constraint with the test_version reference and updated the README stack table with the Gradle version.

## 2026-10-10

- Commit: Updated Flutter SDK and dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-09-19

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-09-12

- Commit: Standardized README License section.
  - Improved the project documentation and clarified how the project is used or maintained.
- Commit: Updated project documentation.
  - Improved the project documentation and clarified how the project is used or maintained.

## 2026-09-07

- Commit: Re-enabled flutter analyze in CI, propagated ResultPattern and added clean arch tests.
  - Improved automated build, analysis, testing, or delivery checks for the project.

## 2026-08-30

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-08-22

- Commit: Use == instead of identical in emitState.
  - Applied the change described by this commit and integrated it into the project history.
- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-08-16

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.
- Commit: Updated dependencies and native folders.
  - Refreshed dependency versions and related build configuration to keep the project current.
- Commit: Updated Android build configuration.
  - Updated the affected project files and kept the implementation aligned with the current requirements.

## 2026-06-21

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-06-07

- Commit: Updated dependencies and native folders.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-05-24

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-05-09

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-04-12

- Commit: Added feature new approaches and code improvements.
  - Corrected behavior and improved implementation quality in the affected area.
- Commit: Added feature stream-state-management.
  - Introduced or expanded the functionality described by this commit.

## 2026-04-11

- Commit: Removed code comment.
  - Applied the change described by this commit and integrated it into the project history.
- Commit: Update project architecture.
  - Refined the project structure and responsibilities to improve maintainability and extensibility.

## 2026-03-29

- Commit: Updated dependencies.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-03-22

- Commit: Updated dependencies and project documentation.
  - Refreshed dependency versions and related build configuration to keep the project current.

## 2026-03-15

- Commit: Added feature new approaches and code improvements.
  - Corrected behavior and improved implementation quality in the affected area.

## 2026-03-14

- Commit: Updated project documentation.
  - Improved the project documentation and clarified how the project is used or maintained.
- Commit: Added feature state-management-abstraction.
  - Introduced or expanded the functionality described by this commit.
- Commit: Initial commit.
  - Established the initial project structure and baseline implementation.
