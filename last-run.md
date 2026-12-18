<!-- og-test run 50367630051 -->
# og-test last run: ❌ Failed: 1 of 1 repositories failed

| | |
|---|---|
| Result | ❌ Failed: 1 of 1 repositories failed |
| Duration | 17 minutes |
| Run | [og-test-workflow #56](https://github.com/owengerig/og-test/actions/runs/50367630051), started 2026-12-18 19:06 UTC |
| Repositories | pintally |
| Skipped | none |
| Version | test build |

Each repository below: click to expand everything needed to troubleshoot it (its Build iOS run is deleted by the
cleanup). This file is replaced by every og-test-workflow run.

<!-- og-test sections -->

<!-- section result=failure -->
<details>
<summary>❌ <b>pintally (1 of 1)</b>: failed (failure) at Build iOS + watchOS · 17 min</summary>

| | |
|---|---|
| Result | ❌ failed |
| Source | https://github.com/owengerig/pintally at `ee267a319641` |
| Bundle ID | `com.ogsoftware.pintally` |
| Built | - |
| Uploaded to TestFlight | no |
| Workflow run | `build-ios.yml` (copied: build-ios.yml set-version.yml store-release.yml undo-version.yml) |
| Started with | `{}` |
| Version | test build |
| og-test-workflow jobs | import: ✅ success · Build iOS: ❌ failure |
| Build iOS run | 50367794799 (failure; deleted by the cleanup) |
| Time | 2026-12-18 19:06 → 19:23 UTC · 17 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ pintally (1 of 1) / Import repository: success (0 min)
❌ pintally (1 of 1) / Run its Build iOS: failure (16 min)
     ❌ step: Wait for Build iOS to finish: failure
⚠️ pintally (1 of 1) / Clean up og-test: in_progress
     ⚠️ step: Write last-run.md: in_progress
     ⚠️ step: Reset main to og-test's own files and last-run.md, without history: pending
     ⚠️ step: Delete other branches: pending
     ⚠️ step: Delete releases and tags: pending
     ⚠️ step: Delete artifacts and caches: pending
     ⚠️ step: Delete earlier workflow runs: pending
     ⚠️ step: Post Checkout og-test: pending
``````


**Log of pintally (1 of 1) / Run its Build iOS** (last 300 lines)

``````text
(nothing)
``````


**Build iOS jobs** (failed steps listed under their job)

``````text
✅ Set version / Set version: success (0 min)
⏹️ Build iOS + watchOS: cancelled (15 min)
⏭️ Store release: skipped (0 min)
⏭️ Undo version: skipped (0 min)
``````


**GitHub annotations**

``````text
FAILURE: The job was not acquired by Runner of type hosted even after multiple attempts
``````


**Error lines from the failed steps** (0)

``````text
(nothing)
``````


**Log of the failed steps** (last 0 of 0 lines)

``````text
(nothing)
``````

</details>
