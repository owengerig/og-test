<!-- og-test run 49583038048 -->
# og-test last run: ✅ Succeeded: all 1 repositories

| | |
|---|---|
| Result | ✅ Succeeded: all 1 repositories |
| Duration | 10 minutes |
| Run | [og-test-workflow #26](https://github.com/owengerig/og-test/actions/runs/49583038048), started 2026-12-15 15:58 UTC |
| Repositories | og-player |
| Skipped | none |
| Version | test build |

Each repository below: click to expand everything needed to troubleshoot it (its Build iOS run is deleted by the
cleanup). This file is replaced by every og-test-workflow run.

<!-- og-test sections -->

<!-- section result=success -->
<details>
<summary>✅ <b>og-player (1 of 1)</b>: succeeded, version unknown (not uploaded to TestFlight) · 10 min</summary>

| | |
|---|---|
| Result | ✅ succeeded |
| Source | https://github.com/owengerig/og-player at `942bcd48fdfd` |
| Bundle ID | `com.ogsoftware.ogplayer` |
| Built | - |
| Uploaded to TestFlight | no |
| Workflow run | `build-ios.yml` (copied: build-ios.yml set-version.yml store-release.yml undo-version.yml) |
| Started with | `{}` |
| Version | test build |
| og-test-workflow jobs | import: ✅ success · Build iOS: ✅ success |
| Build iOS run | 49583149026 (success; deleted by the cleanup) |
| Time | 2026-12-15 15:58 → 16:08 UTC · 10 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ og-player (1 of 1) / Import repository: success (0 min)
✅ og-player (1 of 1) / Run its Build iOS: success (9 min)
⚠️ og-player (1 of 1) / Clean up og-test: in_progress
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
✅ Build iOS + tvOS: success (3 min)
⏭️ Store release: skipped (0 min)
⏭️ Undo version: skipped (0 min)
``````


**GitHub annotations**

``````text
NOTICE: Signing secrets missing (certificate, iOS profile, team ID): building for the Simulators.
``````

</details>
