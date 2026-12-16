<!-- og-test run 49904028665 -->
# og-test last run: ✅ Succeeded: all 2 repositories

| | |
|---|---|
| Result | ✅ Succeeded: all 2 repositories |
| Duration | 23 minutes |
| Run | [og-test-workflow #40](https://github.com/owengerig/og-test/actions/runs/49904028665), started 2026-12-16 21:02 UTC |
| Repositories | Pintally, OG-player |
| Skipped | none |
| Version | test build |

Each repository below: click to expand everything needed to troubleshoot it (its Build iOS run is deleted by the
cleanup). This file is replaced by every og-test-workflow run.

<!-- og-test sections -->

<!-- section result=success -->
<details>
<summary>✅ <b>Pintally (1 of 2)</b>: succeeded, version unknown uploaded to TestFlight · 14 min</summary>

| | |
|---|---|
| Result | ✅ succeeded |
| Source | https://github.com/owengerig/Pintally at `6039e54712e3` |
| Bundle ID | `com.ogsoftware.pintally` |
| Built | - |
| Uploaded to TestFlight | yes |
| Workflow run | `build-ios.yml` (copied: build-ios.yml set-version.yml store-release.yml undo-version.yml) |
| Started with | `{}` |
| Version | test build |
| og-test-workflow jobs | import: ✅ success · Build iOS: ✅ success |
| Build iOS run | 49904115542 (success; deleted by the cleanup) |
| Time | 2026-12-16 21:02 → 21:16 UTC · 14 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ Pintally (1 of 2) / Import repository: success (0 min)
✅ Pintally (1 of 2) / Run its Build iOS: success (13 min)
⚠️ Pintally (1 of 2) / Clean up og-test: in_progress
     ⚠️ step: Checkout og-test: in_progress
     ⚠️ step: Write last-run.md: pending
     ⚠️ step: Reset main to og-test's own files and last-run.md, without history: pending
     ⚠️ step: Delete other branches: pending
     ⚠️ step: Delete releases and tags: pending
     ⚠️ step: Delete artifacts and caches: pending
     ⚠️ step: Delete earlier workflow runs: pending
     ⚠️ step: Post Checkout og-test: pending
``````


**Build iOS jobs** (failed steps listed under their job)

``````text
✅ Set version / Set version: success (0 min)
✅ Build iOS + watchOS: success (8 min)
⏭️ Store release: skipped (0 min)
⏭️ Undo version: skipped (0 min)
``````


**GitHub annotations**

``````text
NOTICE: App Store Connect already has build 17, so this build is 18 instead of 16.
WARNING: IOS_WIDGET_PROVISIONING_PROFILE_BASE64 is not set, so this build leaves out the Apple Watch complication. See README, "Apple Watch complication".
``````

</details>

<!-- section result=success -->
<details>
<summary>✅ <b>OG-player (2 of 2)</b>: succeeded, version unknown uploaded to TestFlight · 9 min</summary>

| | |
|---|---|
| Result | ✅ succeeded |
| Source | https://github.com/owengerig/OG-player at `44b6a2a37c3f` |
| Bundle ID | `com.ogsoftware.ogplayer` |
| Built | - |
| Uploaded to TestFlight | yes |
| Workflow run | `build-ios.yml` (copied: build-ios.yml set-version.yml store-release.yml undo-version.yml) |
| Started with | `{}` |
| Version | test build |
| og-test-workflow jobs | import: ✅ success · Build iOS: ✅ success |
| Build iOS run | 49906930614 (success; deleted by the cleanup) |
| Time | 2026-12-16 21:16 → 21:25 UTC · 9 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ OG-player (2 of 2) / Import repository: success (0 min)
✅ OG-player (2 of 2) / Run its Build iOS: success (8 min)
⚠️ OG-player (2 of 2) / Clean up og-test: in_progress
     ⚠️ step: Checkout og-test: in_progress
     ⚠️ step: Write last-run.md: pending
     ⚠️ step: Reset main to og-test's own files and last-run.md, without history: pending
     ⚠️ step: Delete other branches: pending
     ⚠️ step: Delete releases and tags: pending
     ⚠️ step: Delete artifacts and caches: pending
     ⚠️ step: Delete earlier workflow runs: pending
     ⚠️ step: Post Checkout og-test: pending
``````


**Build iOS jobs** (failed steps listed under their job)

``````text
✅ Set version / Set version: success (0 min)
✅ Build iOS + tvOS: success (7 min)
⏭️ Store release: skipped (0 min)
⏭️ Undo version: skipped (0 min)
``````


**GitHub annotations**

``````text
NOTICE: App Store Connect already has build 8, so this build is 9 instead of 4.
``````

</details>
