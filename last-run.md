<!-- og-test run 46186902128 -->
# og-test last run: ✅ Succeeded: all 2 repositories

| | |
|---|---|
| Result | ✅ Succeeded: all 2 repositories |
| Duration | 58 minutes |
| Run | [og-test-workflow #16](https://github.com/owengerig/og-test/actions/runs/46186902128), started 2026-11-28 20:32 UTC |
| Repositories | 2d-clash, nato-squad |
| Skipped | none |
| Version | patch |

Each repository below: click to expand everything needed to troubleshoot it (its Build iOS run is deleted by the
cleanup). This file is replaced by every og-test-workflow run.

<!-- og-test sections -->

<!-- section result=success -->
<details>
<summary>✅ <b>2d-clash (1 of 2)</b>: succeeded, version 0.3.9 uploaded to TestFlight; 0.3.9 saved in the source repo · 28 min</summary>

| | |
|---|---|
| Result | ✅ succeeded |
| Source | https://github.com/owengerig/2d-clash at `a0a605ddffeb` |
| Bundle ID | `com.ogsoftware.clash2d` |
| Built | version 0.3.9 |
| Uploaded to TestFlight | yes |
| Workflow run | `build-ios.yml` (copied: build-ios.yml unity-ios.yml set-version.yml undo-version.yml) |
| Started with | `{"increment": "patch"}` |
| Version | patch: 0.3.8 → 0.3.9 (saved in the source repo: success) |
| og-test-workflow jobs | import: ✅ success · Build iOS: ✅ success |
| Build iOS run | 46186948319 (success; deleted by the cleanup) |
| Time | 2026-11-28 20:32 → 21:00 UTC · 28 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ 2d-clash (1 of 2) / Import repository: success (0 min)
✅ 2d-clash (1 of 2) / Run its Build iOS: success (28 min)
✅ 2d-clash (1 of 2) / Save the new version in the source repository: success (0 min)
⚠️ 2d-clash (1 of 2) / Clean up og-test: in_progress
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
✅ iOS / Set version / Set version: success (0 min)
✅ iOS / Check signing: success (0 min)
✅ iOS / Export Xcode project (Unity): success (11 min)
✅ iOS / Build with Xcode: success (15 min)
⏭️ iOS / Undo version: skipped (0 min)
``````


**GitHub annotations**

``````text
WARNING: [ServicesCore]: To use Unity's dashboard services, you need to link your Unity project to a project ID. To do this, go to Project Settings to select your organization, select your project and then link a project ID. You also need to make sure your organization has access to the required products. Visit https://dashboard.unity3d.com to sign up.
WARNING:        Library folder does not exist.       Consider setting up caching to speed up your workflow,       if this is not your first build.
``````

</details>

<!-- section result=success -->
<details>
<summary>✅ <b>nato-squad (2 of 2)</b>: succeeded, version 0.3.9 uploaded to TestFlight; 0.3.9 saved in the source repo · 29 min</summary>

| | |
|---|---|
| Result | ✅ succeeded |
| Source | https://github.com/owengerig/nato-squad at `795a87ee3e43` |
| Bundle ID | `com.ogsoftware.natosquad` |
| Built | version 0.3.9 |
| Uploaded to TestFlight | yes |
| Workflow run | `build-ios.yml` (copied: build-ios.yml unity-ios.yml set-version.yml undo-version.yml) |
| Started with | `{"increment": "patch"}` |
| Version | patch: 0.3.8 → 0.3.9 (saved in the source repo: success) |
| og-test-workflow jobs | import: ✅ success · Build iOS: ✅ success |
| Build iOS run | 46189380335 (success; deleted by the cleanup) |
| Time | 2026-11-28 21:00 → 21:29 UTC · 29 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ nato-squad (2 of 2) / Import repository: success (0 min)
✅ nato-squad (2 of 2) / Run its Build iOS: success (29 min)
✅ nato-squad (2 of 2) / Save the new version in the source repository: success (0 min)
⚠️ nato-squad (2 of 2) / Clean up og-test: in_progress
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
✅ iOS / Set version / Set version: success (0 min)
✅ iOS / Check signing: success (0 min)
✅ iOS / Export Xcode project (Unity): success (14 min)
✅ iOS / Build with Xcode: success (14 min)
⏭️ iOS / Undo version: skipped (0 min)
``````


**GitHub annotations**

``````text
WARNING: [NATO Squad] build numbers differ (game shows 2, Android 13, iOS 13); use NATO Squad → Version → Bump Build Only to line them up.
WARNING: [ServicesCore]: To use Unity's dashboard services, you need to link your Unity project to a project ID. To do this, go to Project Settings to select your organization, select your project and then link a project ID. You also need to make sure your organization has access to the required products. Visit https://dashboard.unity3d.com to sign up.
WARNING:        Library folder does not exist.       Consider setting up caching to speed up your workflow,       if this is not your first build.
``````

</details>
