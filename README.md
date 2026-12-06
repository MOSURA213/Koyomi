# Nagori 名残

A hand-printed daily planner for iPhone, built around the Japanese almanac: the 72 microseasons, ma (space left open on purpose), kaizen, ichigo ichie and wabi-sabi habits.

- SwiftUI app + WidgetKit microseason widget, generated with XcodeGen (`project.yml`).
- Every push compiles the app on GitHub Actions. A commit message containing `[testflight]` (or running the workflow by hand) uploads to TestFlight when these repository secrets exist: `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_PRIVATE_KEY`, `APPLE_TEAM_ID`, and `KOYOMI_FONT_KEY` for the licensed fonts.
- The Taylor Penton fonts are licensed and kept encrypted in `fonts.enc`; they are decrypted only during the build.
