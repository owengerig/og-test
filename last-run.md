<!-- og-test run 50386797935 -->
# og-test last run: ❌ Failed: 1 of 1 repositories failed

| | |
|---|---|
| Result | ❌ Failed: 1 of 1 repositories failed |
| Duration | 9 minutes |
| Run | [og-test-workflow #59](https://github.com/owengerig/og-test/actions/runs/50386797935), started 2026-12-18 20:57 UTC |
| Repositories | pintally |
| Skipped | none |
| Version | test build |

Each repository below: click to expand everything needed to troubleshoot it (its Build iOS run is deleted by the
cleanup). This file is replaced by every og-test-workflow run.

<!-- og-test sections -->

<!-- section result=failure -->
<details>
<summary>❌ <b>pintally (1 of 1)</b>: failed (failure) at Build iOS + watchOS › Archive and export .ipa · 9 min</summary>

| | |
|---|---|
| Result | ❌ failed |
| Source | https://github.com/owengerig/pintally at `b1b3d838029f` |
| Bundle ID | `com.ogsoftware.pintally` |
| Built | - |
| Uploaded to TestFlight | no |
| Workflow run | `build-ios.yml` (copied: build-ios.yml set-version.yml store-release.yml undo-version.yml) |
| Started with | `{}` |
| Version | test build |
| og-test-workflow jobs | import: ✅ success · Build iOS: ❌ failure |
| Build iOS run | 50386909790 (failure; deleted by the cleanup) |
| Time | 2026-12-18 20:57 → 21:06 UTC · 9 min |

**og-test-workflow jobs** (failed steps listed under their job)

``````text
✅ pintally (1 of 1) / Import repository: success (0 min)
❌ pintally (1 of 1) / Run its Build iOS: failure (8 min)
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
❌ Build iOS + watchOS: failure (3 min)
     ❌ step: Archive and export .ipa: failure
✅ Undo version / Undo version: success (0 min)
⏭️ Store release: skipped (0 min)
``````


**GitHub annotations**

``````text
FAILURE: Process completed with exit code 65.
NOTICE: Keeping version 1.0.3 (build 28): 1 other run(s) of this repo are still going and may be building these numbers.
``````


**Error lines from the failed steps** (5)

``````text
[Archive and export .ipa] 2026-12-18T21:03:24.1729700Z ^[[36;1m[ -n "$IPA" ] || { echo "::error::No .ipa was produced"; exit 1; }^[[0m
[Archive and export .ipa] 2026-12-18T21:05:34.7068990Z /Users/runner/work/og-test/og-test/ios/PinTally.xcodeproj: error: Provisioning profile "PinTally Watch App Store" doesn't include the Game Center capability. (in target 'PinTallyWatch' from project 'PinTally')
[Archive and export .ipa] 2026-12-18T21:05:34.7168040Z /Users/runner/work/og-test/og-test/ios/PinTally.xcodeproj: error: Provisioning profile "PinTally Watch App Store" doesn't include the com.apple.developer.game-center entitlement. (in target 'PinTallyWatch' from project 'PinTally')
[Archive and export .ipa] 2026-12-18T21:05:34.7264140Z ** ARCHIVE FAILED **
[Archive and export .ipa] 2026-12-18T21:05:35.3702410Z ##[error]Process completed with exit code 65.
``````


**Log of the failed steps** (last 503 of 503 lines)

``````text
[Archive and export .ipa] ﻿2026-12-18T21:03:24.1687350Z ##[group]Run set -o pipefail
[Archive and export .ipa] 2026-12-18T21:03:24.1688240Z ^[[36;1mset -o pipefail^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1688810Z ^[[36;1mxcodebuild -version^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1689670Z ^[[36;1m# DEVELOPMENT_TEAM and CODE_SIGN_STYLE on the command line reach every target, including the Swift packages^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1690920Z ^[[36;1m# Firebase brings in (gRPC, abseil, leveldb, ...). The command-line CODE_SIGN_IDENTITY applies to them too, so^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1692140Z ^[[36;1m# without the team they fail with "Signing for ... requires a development team", and without Manual they^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1693350Z ^[[36;1m# fail with "... is automatically signed for development, but a conflicting code signing identity Apple^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1694490Z ^[[36;1m# Distribution has been manually specified". PinTally's own targets are Manual already (generate.sh).^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1696370Z ^[[36;1mxcodebuild archive \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1696950Z ^[[36;1m  -project PinTally.xcodeproj \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1697520Z ^[[36;1m  -scheme PinTally \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1698100Z ^[[36;1m  -configuration Release \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1698760Z ^[[36;1m  -destination 'generic/platform=iOS' \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1699440Z ^[[36;1m  -archivePath build/PinTally.xcarchive \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1700120Z ^[[36;1m  -skipPackagePluginValidation \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1700740Z ^[[36;1m  -skipMacroValidation \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1701440Z ^[[36;1m  CODE_SIGN_IDENTITY="Apple Distribution" \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1702200Z ^[[36;1m  DEVELOPMENT_TEAM="$TEAM" \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1702810Z ^[[36;1m  CODE_SIGN_STYLE=Manual \^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1703560Z ^[[36;1m  OTHER_CODE_SIGN_FLAGS="--keychain /Users/runner/work/_temp/signing.keychain-db"^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1704350Z ^[[36;1mWIDGET_ENTRY=""^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1704910Z ^[[36;1mif [ -n "$WIDGET_PROFILE_NAME" ]; then^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1705650Z ^[[36;1m  WIDGET_ENTRY="<key>com.ogsoftware.pintally.watchkitapp.widgets</key><string>$WIDGET_PROFILE_NAME</string>"^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1717860Z ^[[36;1mfi^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1718360Z ^[[36;1mcat > build/ExportOptions.plist <<PLIST^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1719070Z ^[[36;1m***^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1719700Z ^[[36;1m***^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1720160Z ^[[36;1m***^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1720560Z ^[[36;1m  <key>method</key><string>app-store-connect</string>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1721070Z ^[[36;1m  <key>teamID</key><string>$TEAM</string>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1721560Z ^[[36;1m  <key>signingStyle</key><string>manual</string>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1722140Z ^[[36;1m  <key>signingCertificate</key><string>Apple Distribution</string>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1723780Z ^[[36;1m  <key>provisioningProfiles</key>***^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1724460Z ^[[36;1m    <key>com.ogsoftware.pintally</key><string>$APP_PROFILE_NAME</string>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1725260Z ^[[36;1m    <key>com.ogsoftware.pintally.watchkitapp</key><string>$WATCH_PROFILE_NAME</string>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1725850Z ^[[36;1m    $WIDGET_ENTRY^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1726290Z ^[[36;1m  ***^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1726720Z ^[[36;1m  <key>uploadSymbols</key><true/>^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1727170Z ^[[36;1m***^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1727490Z ^[[36;1mPLIST^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1728230Z ^[[36;1mxcodebuild -exportArchive -archivePath build/PinTally.xcarchive -exportOptionsPlist build/ExportOptions.plist -exportPath build/export^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1729130Z ^[[36;1mIPA=$(find build/export -name '*.ipa' | head -n1)^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1729700Z ^[[36;1m[ -n "$IPA" ] || { echo "::error::No .ipa was produced"; exit 1; }^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1730190Z ^[[36;1mmkdir -p ../out^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1730610Z ^[[36;1mcp "$IPA" "../out/PinTally-$TAG.ipa"^[[0m
[Archive and export .ipa] 2026-12-18T21:03:24.1772830Z shell: /bin/bash -e {0}
[Archive and export .ipa] 2026-12-18T21:03:24.1773200Z env:
[Archive and export .ipa] 2026-12-18T21:03:24.1773590Z   BUILD_SHA: 84b2459861e96c411773c6b5b027bc4f746655d3
[Archive and export .ipa] 2026-12-18T21:03:24.1774090Z   TEAM: ***
[Archive and export .ipa] 2026-12-18T21:03:24.1774450Z   APP_PROFILE_NAME: PinTally App Store
[Archive and export .ipa] 2026-12-18T21:03:24.1774890Z   WATCH_PROFILE_NAME: PinTally Watch App Store
[Archive and export .ipa] 2026-12-18T21:03:24.1776180Z   WIDGET_PROFILE_NAME: PinTally Watch Complication App Store
[Archive and export .ipa] 2026-12-18T21:03:24.1776640Z   TAG: ios-v1.0.3-build28
[Archive and export .ipa] 2026-12-18T21:03:24.1776990Z ##[endgroup]
[Archive and export .ipa] 2026-12-18T21:03:24.5574890Z Xcode 27.3
[Archive and export .ipa] 2026-12-18T21:03:24.5576810Z Build version 27C47
[Archive and export .ipa] 2026-12-18T21:03:26.1891050Z Command line invocation:
[Archive and export .ipa] 2026-12-18T21:03:26.2015280Z     /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/usr/bin/xcodebuild archive -project PinTally.xcodeproj -scheme PinTally -configuration Release -destination generic/platform=iOS -archivePath build/PinTally.xcarchive -skipPackagePluginValidation -skipMacroValidation "CODE_SIGN_IDENTITY=Apple Distribution" DEVELOPMENT_TEAM=*** CODE_SIGN_STYLE=Manual "OTHER_CODE_SIGN_FLAGS=--keychain /Users/runner/work/_temp/signing.keychain-db"
[Archive and export .ipa] 2026-12-18T21:03:26.2118750Z 
[Archive and export .ipa] 2026-12-18T21:03:26.2145440Z Build settings from command line:
[Archive and export .ipa] 2026-12-18T21:03:26.2146040Z     CODE_SIGN_IDENTITY = Apple Distribution
[Archive and export .ipa] 2026-12-18T21:03:26.2146660Z     CODE_SIGN_STYLE = Manual
[Archive and export .ipa] 2026-12-18T21:03:26.2147610Z     DEVELOPMENT_TEAM = ***
[Archive and export .ipa] 2026-12-18T21:03:26.2148320Z     OTHER_CODE_SIGN_FLAGS = --keychain /Users/runner/work/_temp/signing.keychain-db
[Archive and export .ipa] 2026-12-18T21:03:26.2148830Z 
[Archive and export .ipa] 2026-12-18T21:03:32.7348190Z Resolve Package Graph
[Archive and export .ipa] 2026-12-18T21:03:32.8091820Z 
[Archive and export .ipa] 2026-12-18T21:03:32.8200710Z Fetching from https://github.com/firebase/firebase-ios-sdk
[Archive and export .ipa] 2026-12-18T21:03:51.7704800Z 
[Archive and export .ipa] 2026-12-18T21:04:00.7231820Z Fetching from https://github.com/google/interop-ios-for-google-sdks.git
[Archive and export .ipa] 2026-12-18T21:04:01.4080320Z 
[Archive and export .ipa] 2026-12-18T21:04:01.4162730Z Fetching from https://github.com/google/app-check.git
[Archive and export .ipa] 2026-12-18T21:04:01.4173840Z 
[Archive and export .ipa] 2026-12-18T21:04:01.4212880Z Fetching from https://github.com/google/grpc-binary.git
[Archive and export .ipa] 2026-12-18T21:04:01.8365390Z 
[Archive and export .ipa] 2026-12-18T21:04:01.8367240Z Fetching from https://github.com/firebase/leveldb.git
[Archive and export .ipa] 2026-12-18T21:04:01.9688180Z 
[Archive and export .ipa] 2026-12-18T21:04:01.9689350Z Fetching from https://github.com/google/abseil-cpp-binary.git
[Archive and export .ipa] 2026-12-18T21:04:02.2572690Z 
[Archive and export .ipa] 2026-12-18T21:04:02.2573650Z Fetching from https://github.com/firebase/nanopb.git
[Archive and export .ipa] 2026-12-18T21:04:02.6463670Z 
[Archive and export .ipa] 2026-12-18T21:04:02.6537090Z Fetching from https://github.com/google/gtm-session-fetcher.git
[Archive and export .ipa] 2026-12-18T21:04:03.0345040Z 
[Archive and export .ipa] 2026-12-18T21:04:03.0367530Z Fetching from https://github.com/google/GoogleUtilities.git
[Archive and export .ipa] 2026-12-18T21:04:03.2486700Z 
[Archive and export .ipa] 2026-12-18T21:04:03.2491090Z Fetching from https://github.com/google/GoogleDataTransport.git
[Archive and export .ipa] 2026-12-18T21:04:03.6348000Z 
[Archive and export .ipa] 2026-12-18T21:04:03.6350430Z Fetching from https://github.com/google/GoogleAppMeasurement.git
[Archive and export .ipa] 2026-12-18T21:04:03.7267000Z 
[Archive and export .ipa] 2026-12-18T21:04:03.7268410Z Fetching from https://github.com/apple/swift-protobuf.git
[Archive and export .ipa] 2026-12-18T21:04:09.4260770Z 
[Archive and export .ipa] 2026-12-18T21:04:09.4287240Z Fetching from https://github.com/google/promises.git
[Archive and export .ipa] 2026-12-18T21:04:09.4289440Z 
[Archive and export .ipa] 2026-12-18T21:04:11.2765270Z Fetching from https://github.com/googleads/google-ads-on-device-conversion-ios-sdk
[Archive and export .ipa] 2026-12-18T21:04:11.6866480Z 
[Archive and export .ipa] 2026-12-18T21:04:18.7887440Z Creating working copy of package ‘GoogleDataTransport’
[Archive and export .ipa] 2026-12-18T21:04:18.8423380Z 
[Archive and export .ipa] 2026-12-18T21:04:18.8487840Z Checking out 10.1.1 of package ‘GoogleDataTransport’
[Archive and export .ipa] 2026-12-18T21:04:19.8327900Z 
[Archive and export .ipa] 2026-12-18T21:04:19.9432000Z Creating working copy of package ‘nanopb’
[Archive and export .ipa] 2026-12-18T21:04:20.6862850Z 
[Archive and export .ipa] 2026-12-18T21:04:20.6884490Z Checking out 2.30910.1 of package ‘nanopb’
[Archive and export .ipa] 2026-12-18T21:04:24.0068070Z 
[Archive and export .ipa] 2026-12-18T21:04:24.1232950Z Creating working copy of package ‘leveldb’
[Archive and export .ipa] 2026-12-18T21:04:24.8810390Z 
[Archive and export .ipa] 2026-12-18T21:04:24.8919390Z Checking out 1.22.5 of package ‘leveldb’
[Archive and export .ipa] 2026-12-18T21:04:25.1207680Z 
[Archive and export .ipa] 2026-12-18T21:04:25.1755400Z Creating working copy of package ‘swift-protobuf’
[Archive and export .ipa] 2026-12-18T21:04:25.2816500Z 
[Archive and export .ipa] 2026-12-18T21:04:25.2835930Z Checking out 1.44.0 of package ‘swift-protobuf’
[Archive and export .ipa] 2026-12-18T21:04:26.6610540Z 
[Archive and export .ipa] 2026-12-18T21:04:26.7099710Z Creating working copy of package ‘interop-ios-for-google-sdks’
[Archive and export .ipa] 2026-12-18T21:04:26.7763420Z 
[Archive and export .ipa] 2026-12-18T21:04:26.7770720Z Checking out 101.0.0 of package ‘interop-ios-for-google-sdks’
[Archive and export .ipa] 2026-12-18T21:04:26.8372990Z 
[Archive and export .ipa] 2026-12-18T21:04:26.8839770Z Creating working copy of package ‘app-check’
[Archive and export .ipa] 2026-12-18T21:04:26.9522340Z 
[Archive and export .ipa] 2026-12-18T21:04:26.9525450Z Checking out 11.3.2 of package ‘app-check’
[Archive and export .ipa] 2026-12-18T21:04:27.4074770Z 
[Archive and export .ipa] 2026-12-18T21:04:27.4592620Z Creating working copy of package ‘gtm-session-fetcher’
[Archive and export .ipa] 2026-12-18T21:04:27.5047490Z 
[Archive and export .ipa] 2026-12-18T21:04:27.5050840Z Checking out 4.5.0 of package ‘gtm-session-fetcher’
[Archive and export .ipa] 2026-12-18T21:04:27.5862100Z 
[Archive and export .ipa] 2026-12-18T21:04:27.6292310Z Creating working copy of package ‘google-ads-on-device-conversion-ios-sdk’
[Archive and export .ipa] 2026-12-18T21:04:27.6645480Z 
[Archive and export .ipa] 2026-12-18T21:04:27.6649520Z Checking out 2.3.0 of package ‘google-ads-on-device-conversion-ios-sdk’
[Archive and export .ipa] 2026-12-18T21:04:27.6925590Z 
[Archive and export .ipa] 2026-12-18T21:04:27.7215240Z Creating working copy of package ‘promises’
[Archive and export .ipa] 2026-12-18T21:04:27.7753920Z 
[Archive and export .ipa] 2026-12-18T21:04:27.7759100Z Checking out 2.4.1 of package ‘promises’
[Archive and export .ipa] 2026-12-18T21:04:27.8523160Z 
[Archive and export .ipa] 2026-12-18T21:04:27.8880710Z Creating working copy of package ‘GoogleUtilities’
[Archive and export .ipa] 2026-12-18T21:04:27.9565920Z 
[Archive and export .ipa] 2026-12-18T21:04:27.9568480Z Checking out 8.1.6 of package ‘GoogleUtilities’
[Archive and export .ipa] 2026-12-18T21:04:28.0181860Z 
[Archive and export .ipa] 2026-12-18T21:04:28.0481500Z Creating working copy of package ‘firebase-ios-sdk’
[Archive and export .ipa] 2026-12-18T21:04:28.3112400Z 
[Archive and export .ipa] 2026-12-18T21:04:28.3115280Z Checking out 11.15.0 of package ‘firebase-ios-sdk’
[Archive and export .ipa] 2026-12-18T21:04:30.2242520Z 
[Archive and export .ipa] 2026-12-18T21:04:30.2634870Z Creating working copy of package ‘grpc-binary’
[Archive and export .ipa] 2026-12-18T21:04:30.3103770Z 
[Archive and export .ipa] 2026-12-18T21:04:30.3106640Z Checking out 1.69.1 of package ‘grpc-binary’
[Archive and export .ipa] 2026-12-18T21:04:30.3391000Z 
[Archive and export .ipa] 2026-12-18T21:04:30.3685840Z Creating working copy of package ‘abseil-cpp-binary’
[Archive and export .ipa] 2026-12-18T21:04:30.4284870Z 
[Archive and export .ipa] 2026-12-18T21:04:30.4289840Z Checking out 1.2024072200.0 of package ‘abseil-cpp-binary’
[Archive and export .ipa] 2026-12-18T21:04:30.4565760Z 
[Archive and export .ipa] 2026-12-18T21:04:30.4942640Z Creating working copy of package ‘GoogleAppMeasurement’
[Archive and export .ipa] 2026-12-18T21:04:30.5392780Z 
[Archive and export .ipa] 2026-12-18T21:04:30.5396250Z Checking out 11.15.0 of package ‘GoogleAppMeasurement’
[Archive and export .ipa] 2026-12-18T21:04:30.5776780Z 
[Archive and export .ipa] 2026-12-18T21:05:09.5380320Z 
[Archive and export .ipa] 2026-12-18T21:05:09.5382120Z Resolved source packages:
[Archive and export .ipa] 2026-12-18T21:05:09.5385330Z   Promises: https://github.com/google/promises.git @ 2.4.1
[Archive and export .ipa] 2026-12-18T21:05:09.5387430Z   GoogleDataTransport: https://github.com/google/GoogleDataTransport.git @ 10.1.1
[Archive and export .ipa] 2026-12-18T21:05:09.5389780Z   GoogleAppMeasurement: https://github.com/google/GoogleAppMeasurement.git @ 11.15.0
[Archive and export .ipa] 2026-12-18T21:05:09.5392070Z   SwiftProtobuf: https://github.com/apple/swift-protobuf.git @ 1.44.0
[Archive and export .ipa] 2026-12-18T21:05:09.5393970Z   GoogleUtilities: https://github.com/google/GoogleUtilities.git @ 8.1.6
[Archive and export .ipa] 2026-12-18T21:05:09.5395950Z   abseil: https://github.com/google/abseil-cpp-binary.git @ 1.2024072200.0
[Archive and export .ipa] 2026-12-18T21:05:09.5421440Z   GoogleAdsOnDeviceConversion: https://github.com/googleads/google-ads-on-device-conversion-ios-sdk @ 2.3.0
[Archive and export .ipa] 2026-12-18T21:05:09.5422460Z   GTMSessionFetcher: https://github.com/google/gtm-session-fetcher.git @ 4.5.0
[Archive and export .ipa] 2026-12-18T21:05:09.5423340Z   nanopb: https://github.com/firebase/nanopb.git @ 2.30910.1
[Archive and export .ipa] 2026-12-18T21:05:09.5424660Z   gRPC: https://github.com/google/grpc-binary.git @ 1.69.1
[Archive and export .ipa] 2026-12-18T21:05:09.5426770Z   leveldb: https://github.com/firebase/leveldb.git @ 1.22.5
[Archive and export .ipa] 2026-12-18T21:05:09.5428670Z   Firebase: https://github.com/firebase/firebase-ios-sdk @ 11.15.0
[Archive and export .ipa] 2026-12-18T21:05:09.5429610Z   InteropForGoogle: https://github.com/google/interop-ios-for-google-sdks.git @ 101.0.0
[Archive and export .ipa] 2026-12-18T21:05:09.5430520Z   AppCheck: https://github.com/google/app-check.git @ 11.3.2
[Archive and export .ipa] 2026-12-18T21:05:09.5431380Z 
[Archive and export .ipa] 2026-12-18T21:05:09.6030930Z 2026-12-18 21:05:09.602 xcodebuild[1565:7856] [MT] IDESchemeActionsInvocationRecord: Device <DVTiPhonePlaceholder: 0x781e69fd40 (Any iOS Device | undefined_arch)> is missing operatingSystemVersion, operatingSystemVersionWithBuildNumber.
[Archive and export .ipa] 2026-12-18T21:05:09.6538320Z note: Using codesigning identity override: Apple Distribution
[Archive and export .ipa] 2026-12-18T21:05:10.7661600Z ComputePackagePrebuildTargetDependencyGraph
[Archive and export .ipa] 2026-12-18T21:05:15.2393980Z 
[Archive and export .ipa] 2026-12-18T21:05:15.2470700Z Prepare packages
[Archive and export .ipa] 2026-12-18T21:05:15.2503030Z 
[Archive and export .ipa] 2026-12-18T21:05:15.2563720Z CreateBuildRequest
[Archive and export .ipa] 2026-12-18T21:05:15.2565520Z 
[Archive and export .ipa] 2026-12-18T21:05:15.2566340Z SendProjectDescription
[Archive and export .ipa] 2026-12-18T21:05:15.8428500Z 
[Archive and export .ipa] 2026-12-18T21:05:15.8429930Z CreateBuildOperation
[Archive and export .ipa] 2026-12-18T21:05:15.8578770Z 
[Archive and export .ipa] 2026-12-18T21:05:15.8604630Z ComputeTargetDependencyGraph
[Archive and export .ipa] 2026-12-18T21:05:17.9929360Z note: Building targets in dependency order
[Archive and export .ipa] 2026-12-18T21:05:18.0084410Z note: Target dependency graph (72 targets)
[Archive and export .ipa] 2026-12-18T21:05:18.0099220Z     Target 'PinTally' in project 'PinTally'
[Archive and export .ipa] 2026-12-18T21:05:18.0107750Z         ➜ Explicit dependency on target 'PinTallyWatch' in project 'PinTally'
[Archive and export .ipa] 2026-12-18T21:05:18.0109300Z         ➜ Explicit dependency on target 'FirebaseAuth-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0110340Z         ➜ Explicit dependency on target 'FirebaseFirestore-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0111600Z         ➜ Explicit dependency on target 'FirebaseAI-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0112830Z         ➜ Explicit dependency on target 'FirebaseAppCheck-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0114330Z     Target 'FirebaseAppCheck-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0118390Z         ➜ Explicit dependency on target 'FirebaseAppCheck' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0123400Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0127710Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0128820Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0129930Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0131120Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0132190Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0133230Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0134170Z         ➜ Explicit dependency on target 'AppCheckCore-product' in project 'AppCheck'
[Archive and export .ipa] 2026-12-18T21:05:18.0135410Z         ➜ Explicit dependency on target 'GULUserDefaults-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0136270Z     Target 'FirebaseAppCheck' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0137150Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0138110Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0138970Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0141670Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0142570Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0143730Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0144800Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0152900Z         ➜ Explicit dependency on target 'AppCheckCore-product' in project 'AppCheck'
[Archive and export .ipa] 2026-12-18T21:05:18.0153950Z         ➜ Explicit dependency on target 'GULUserDefaults-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0154820Z     Target 'AppCheckCore-product' in project 'AppCheck'
[Archive and export .ipa] 2026-12-18T21:05:18.0155760Z         ➜ Explicit dependency on target 'AppCheckCore' in project 'AppCheck'
[Archive and export .ipa] 2026-12-18T21:05:18.0183660Z         ➜ Explicit dependency on target 'FBLPromises-product' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0184980Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0185910Z         ➜ Explicit dependency on target 'GULUserDefaults-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0186710Z     Target 'AppCheckCore' in project 'AppCheck'
[Archive and export .ipa] 2026-12-18T21:05:18.0188270Z         ➜ Explicit dependency on target 'FBLPromises-product' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0189170Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0190150Z         ➜ Explicit dependency on target 'GULUserDefaults-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0190980Z     Target 'GULUserDefaults-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0191860Z         ➜ Explicit dependency on target 'GoogleUtilities-UserDefaults' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0195260Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-UserDefaults' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0196530Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0198010Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0199050Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0200080Z     Target 'GoogleUtilities-UserDefaults' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0201110Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-UserDefaults' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0202270Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0203320Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0204410Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0205470Z     Target 'GoogleUtilities_GoogleUtilities-UserDefaults' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0206460Z     Target 'FBLPromises-product' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0207570Z         ➜ Explicit dependency on target 'FBLPromises' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0208590Z         ➜ Explicit dependency on target 'Promises_FBLPromises' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0209420Z     Target 'FBLPromises' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0210300Z         ➜ Explicit dependency on target 'Promises_FBLPromises' in project 'Promises'
[Archive and export .ipa] 2026-12-18T21:05:18.0211280Z     Target 'Promises_FBLPromises' in project 'Promises' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0212200Z     Target 'FirebaseAI-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0212970Z         ➜ Explicit dependency on target 'FirebaseAI' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0213950Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0215890Z         ➜ Explicit dependency on target 'FirebaseAuthInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0216790Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0217740Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0218670Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0219520Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0220370Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0221480Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0223120Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0223880Z     Target 'FirebaseAI' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0224880Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0225930Z         ➜ Explicit dependency on target 'FirebaseAuthInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0227060Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0228620Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0229530Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0230460Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0231260Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0232060Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0233250Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0234320Z     Target 'FirebaseFirestore-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0235160Z         ➜ Explicit dependency on target 'FirebaseFirestoreTarget' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0236240Z         ➜ Explicit dependency on target 'FirebaseFirestoreInternalWrapper' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0237310Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0238270Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0239130Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0239960Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0240850Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0241760Z         ➜ Explicit dependency on target 'FirebaseSharedSwift' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0242610Z         ➜ Explicit dependency on target 'FirebaseFirestore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0243490Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0244440Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0245370Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0246230Z         ➜ Explicit dependency on target 'abseil-product' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0247460Z         ➜ Explicit dependency on target 'gRPC-C++-product' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0248220Z         ➜ Explicit dependency on target 'nanopb-product' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0248940Z         ➜ Explicit dependency on target 'leveldb-product' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0249560Z     Target 'FirebaseFirestoreTarget' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0250360Z         ➜ Explicit dependency on target 'FirebaseFirestoreInternalWrapper' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0253690Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0254460Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0255160Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0255880Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0256620Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0257460Z         ➜ Explicit dependency on target 'FirebaseSharedSwift' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0258250Z         ➜ Explicit dependency on target 'FirebaseFirestore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0258990Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0260100Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0260880Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0261570Z         ➜ Explicit dependency on target 'abseil-product' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0262320Z         ➜ Explicit dependency on target 'gRPC-C++-product' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0263580Z         ➜ Explicit dependency on target 'nanopb-product' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0264280Z         ➜ Explicit dependency on target 'leveldb-product' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0264870Z     Target 'FirebaseFirestore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0265540Z         ➜ Explicit dependency on target 'Firebase_FirebaseFirestore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0266360Z         ➜ Explicit dependency on target 'FirebaseFirestoreInternalWrapper' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0267160Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0267900Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0268560Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0269670Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0270530Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0271470Z         ➜ Explicit dependency on target 'FirebaseSharedSwift' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0272290Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0273040Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0273800Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0274640Z         ➜ Explicit dependency on target 'abseil-product' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0276050Z         ➜ Explicit dependency on target 'gRPC-C++-product' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0276880Z         ➜ Explicit dependency on target 'nanopb-product' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0277650Z         ➜ Explicit dependency on target 'leveldb-product' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0278250Z     Target 'leveldb-product' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0278850Z         ➜ Explicit dependency on target 'leveldb' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0279540Z         ➜ Explicit dependency on target 'leveldb_leveldb' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0280070Z     Target 'leveldb' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0280630Z         ➜ Explicit dependency on target 'leveldb_leveldb' in project 'leveldb'
[Archive and export .ipa] 2026-12-18T21:05:18.0281240Z     Target 'leveldb_leveldb' in project 'leveldb' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0281790Z     Target 'nanopb-product' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0282450Z         ➜ Explicit dependency on target 'nanopb' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0283780Z         ➜ Explicit dependency on target 'nanopb_nanopb' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0284440Z     Target 'nanopb' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0289020Z         ➜ Explicit dependency on target 'nanopb_nanopb' in project 'nanopb'
[Archive and export .ipa] 2026-12-18T21:05:18.0306870Z     Target 'nanopb_nanopb' in project 'nanopb' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0308290Z     Target 'gRPC-C++-product' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0309940Z         ➜ Explicit dependency on target 'grpcppWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0311630Z         ➜ Explicit dependency on target 'gRPC_grpcppWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0313280Z         ➜ Explicit dependency on target 'grpcWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0314880Z         ➜ Explicit dependency on target 'opensslWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0316540Z         ➜ Explicit dependency on target 'abseil-product' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0317960Z     Target 'grpcppWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0319400Z         ➜ Explicit dependency on target 'gRPC_grpcppWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0321050Z         ➜ Explicit dependency on target 'grpcWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0322730Z         ➜ Explicit dependency on target 'opensslWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0325970Z         ➜ Explicit dependency on target 'abseil-product' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0327380Z     Target 'opensslWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0328920Z         ➜ Explicit dependency on target 'gRPC_opensslWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0330480Z     Target 'gRPC_opensslWrapper' in project 'gRPC' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0331820Z     Target 'grpcWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0333330Z         ➜ Explicit dependency on target 'gRPC_grpcWrapper' in project 'gRPC'
[Archive and export .ipa] 2026-12-18T21:05:18.0334940Z     Target 'gRPC_grpcWrapper' in project 'gRPC' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0336420Z     Target 'gRPC_grpcppWrapper' in project 'gRPC' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0337750Z     Target 'abseil-product' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0339450Z         ➜ Explicit dependency on target 'abslWrapper' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0341440Z         ➜ Explicit dependency on target 'abseil_abslWrapper' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0343050Z     Target 'abslWrapper' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0344520Z         ➜ Explicit dependency on target 'abseil_abslWrapper' in project 'abseil'
[Archive and export .ipa] 2026-12-18T21:05:18.0346080Z     Target 'abseil_abslWrapper' in project 'abseil' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0347720Z     Target 'Firebase_FirebaseFirestore' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0349400Z     Target 'FirebaseSharedSwift' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0351150Z     Target 'FirebaseFirestoreInternalWrapper' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0352740Z     Target 'FirebaseAuth-product' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0354280Z         ➜ Explicit dependency on target 'FirebaseAuth' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0356010Z         ➜ Explicit dependency on target 'Firebase_FirebaseAuth' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0357840Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0359670Z         ➜ Explicit dependency on target 'FirebaseAuthInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0361450Z         ➜ Explicit dependency on target 'FirebaseAuthInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0363140Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0364840Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0366560Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0368500Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0370550Z         ➜ Explicit dependency on target 'RecaptchaInterop-product' in project 'InteropForGoogle'
[Archive and export .ipa] 2026-12-18T21:05:18.0371390Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0372190Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0372960Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0373750Z         ➜ Explicit dependency on target 'GULAppDelegateSwizzler-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0374630Z         ➜ Explicit dependency on target 'GTMSessionFetcherCore-product' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0375290Z     Target 'FirebaseAuth' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0375910Z         ➜ Explicit dependency on target 'Firebase_FirebaseAuth' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0376650Z         ➜ Explicit dependency on target 'FirebaseAppCheckInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0377380Z         ➜ Explicit dependency on target 'FirebaseAuthInterop' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0378100Z         ➜ Explicit dependency on target 'FirebaseAuthInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0378960Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0379970Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0380730Z         ➜ Explicit dependency on target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0381460Z         ➜ Explicit dependency on target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0382240Z         ➜ Explicit dependency on target 'RecaptchaInterop-product' in project 'InteropForGoogle'
[Archive and export .ipa] 2026-12-18T21:05:18.0383030Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0383790Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0384590Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0385390Z         ➜ Explicit dependency on target 'GULAppDelegateSwizzler-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0386260Z         ➜ Explicit dependency on target 'GTMSessionFetcherCore-product' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0387020Z     Target 'GTMSessionFetcherCore-product' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0387760Z         ➜ Explicit dependency on target 'GTMSessionFetcherCore' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0388620Z         ➜ Explicit dependency on target 'GTMSessionFetcher_GTMSessionFetcherCore' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0389360Z     Target 'GTMSessionFetcherCore' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0390160Z         ➜ Explicit dependency on target 'GTMSessionFetcher_GTMSessionFetcherCore' in project 'GTMSessionFetcher'
[Archive and export .ipa] 2026-12-18T21:05:18.0391060Z     Target 'GTMSessionFetcher_GTMSessionFetcherCore' in project 'GTMSessionFetcher' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0391890Z     Target 'GULAppDelegateSwizzler-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0392690Z         ➜ Explicit dependency on target 'GoogleUtilities-AppDelegateSwizzler' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0393650Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-AppDelegateSwizzler' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0394570Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0395390Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0396200Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0396980Z         ➜ Explicit dependency on target 'GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0398480Z         ➜ Explicit dependency on target 'GoogleUtilities-Reachability' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0399390Z         ➜ Explicit dependency on target 'GoogleUtilities-Network' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0400910Z     Target 'GoogleUtilities-AppDelegateSwizzler' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0403820Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-AppDelegateSwizzler' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0406210Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0408350Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0410550Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0412770Z         ➜ Explicit dependency on target 'GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0415140Z         ➜ Explicit dependency on target 'GoogleUtilities-Reachability' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0417640Z         ➜ Explicit dependency on target 'GoogleUtilities-Network' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0419350Z     Target 'GoogleUtilities-Network' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0422810Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-Network' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0425100Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0427450Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0429630Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0431680Z         ➜ Explicit dependency on target 'GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0434260Z         ➜ Explicit dependency on target 'GoogleUtilities-Reachability' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0436010Z     Target 'GoogleUtilities_GoogleUtilities-Network' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0437100Z     Target 'GoogleUtilities-Reachability' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0438150Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-Reachability' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0439050Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0439870Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0440670Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0441560Z     Target 'GoogleUtilities_GoogleUtilities-Reachability' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0442680Z     Target 'GoogleUtilities_GoogleUtilities-AppDelegateSwizzler' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0443450Z     Target 'FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0444160Z         ➜ Explicit dependency on target 'Firebase_FirebaseCoreExtension' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0444950Z     Target 'Firebase_FirebaseCoreExtension' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0445640Z     Target 'FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0446270Z         ➜ Explicit dependency on target 'Firebase_FirebaseCore' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0446940Z         ➜ Explicit dependency on target 'Firebase' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0447900Z         ➜ Explicit dependency on target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0448720Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0460970Z         ➜ Explicit dependency on target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0462140Z         ➜ Explicit dependency on target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0463680Z     Target 'GULLogger-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0464450Z         ➜ Explicit dependency on target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0465640Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0466730Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0467640Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0468370Z     Target 'GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0469170Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-Logger' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0470150Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0471080Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0471900Z     Target 'GoogleUtilities_GoogleUtilities-Logger' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0473530Z     Target 'GULEnvironment-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0474410Z         ➜ Explicit dependency on target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0475400Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0476380Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0477180Z     Target 'GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0478240Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-Environment' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0479170Z         ➜ Explicit dependency on target 'third-party-IsAppEncrypted' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0480030Z     Target 'third-party-IsAppEncrypted' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0480880Z     Target 'GoogleUtilities_GoogleUtilities-Environment' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0481660Z     Target 'Firebase_FirebaseCore' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0482250Z     Target 'FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0482960Z         ➜ Explicit dependency on target 'Firebase_FirebaseCoreInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0483790Z         ➜ Explicit dependency on target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0484430Z     Target 'GULNSData-product' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0485150Z         ➜ Explicit dependency on target 'GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0486330Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0487150Z     Target 'GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0488010Z         ➜ Explicit dependency on target 'GoogleUtilities_GoogleUtilities-NSData' in project 'GoogleUtilities'
[Archive and export .ipa] 2026-12-18T21:05:18.0488840Z     Target 'GoogleUtilities_GoogleUtilities-NSData' in project 'GoogleUtilities' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0489700Z     Target 'Firebase_FirebaseCoreInternal' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0490320Z     Target 'Firebase' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0490980Z     Target 'FirebaseAuthInternal' in project 'Firebase'
[Archive and export .ipa] 2026-12-18T21:05:18.0491670Z         ➜ Explicit dependency on target 'RecaptchaInterop-product' in project 'InteropForGoogle'
[Archive and export .ipa] 2026-12-18T21:05:18.0493010Z     Target 'RecaptchaInterop-product' in project 'InteropForGoogle'
[Archive and export .ipa] 2026-12-18T21:05:18.0493800Z         ➜ Explicit dependency on target 'RecaptchaInterop' in project 'InteropForGoogle'
[Archive and export .ipa] 2026-12-18T21:05:18.0494650Z     Target 'RecaptchaInterop' in project 'InteropForGoogle' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0495350Z     Target 'FirebaseAuthInterop' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0496000Z     Target 'FirebaseAppCheckInterop' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0496630Z     Target 'Firebase_FirebaseAuth' in project 'Firebase' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0497250Z     Target 'PinTallyWatch' in project 'PinTally'
[Archive and export .ipa] 2026-12-18T21:05:18.0497880Z         ➜ Explicit dependency on target 'PinTallyWatchWidgets' in project 'PinTally'
[Archive and export .ipa] 2026-12-18T21:05:18.0498520Z     Target 'PinTallyWatchWidgets' in project 'PinTally' (no dependencies)
[Archive and export .ipa] 2026-12-18T21:05:18.0498890Z 
[Archive and export .ipa] 2026-12-18T21:05:18.0499110Z GatherProvisioningInputs
[Archive and export .ipa] 2026-12-18T21:05:18.5134690Z 
[Archive and export .ipa] 2026-12-18T21:05:18.5798280Z CreateBuildDescription
[Archive and export .ipa] 2026-12-18T21:05:25.6408940Z 
[Archive and export .ipa] 2026-12-18T21:05:25.6410640Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/swiftc --version
[Archive and export .ipa] 2026-12-18T21:05:26.2232380Z 
[Archive and export .ipa] 2026-12-18T21:05:26.2335930Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/usr/bin/actool --print-asset-tag-combinations --output-format xml1 /Users/runner/work/og-test/og-test/ios/PinTallyWatch/Assets.xcassets
[Archive and export .ipa] 2026-12-18T21:05:30.0243550Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0248550Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -v -E -dM -arch arm64 -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -x objective-c -c /dev/null
[Archive and export .ipa] 2026-12-18T21:05:30.0250490Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0252470Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -v -E -dM -arch arm64 -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -x c -c /dev/null
[Archive and export .ipa] 2026-12-18T21:05:30.0258760Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0260310Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -v -E -dM -arch arm64 -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -x c++ -c /dev/null
[Archive and export .ipa] 2026-12-18T21:05:30.0288290Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0295590Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/usr/bin/actool --print-asset-tag-combinations --output-format xml1 /Users/runner/work/og-test/og-test/ios/PinTally/Assets.xcassets
[Archive and export .ipa] 2026-12-18T21:05:30.0840960Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0845710Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -v -E -dM -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/WatchOS.platform/Developer/SDKs/WatchOS27.3.sdk -x c -c /dev/null
[Archive and export .ipa] 2026-12-18T21:05:30.0849320Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0852490Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -v -E -dM -isysroot /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.sdk -x c -c /dev/null
[Archive and export .ipa] 2026-12-18T21:05:30.0855760Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0866200Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld -version_details
[Archive and export .ipa] 2026-12-18T21:05:30.0871770Z 
[Archive and export .ipa] 2026-12-18T21:05:30.0872580Z ExecuteExternalTool /Applications/Xcode_27.3_Release_Candidate.app/Contents/Developer/usr/bin/actool --version --output-format xml1
[Archive and export .ipa] 2026-12-18T21:05:30.0879720Z 
[Archive and export .ipa] 2026-12-18T21:05:34.6853670Z Build description signature: 78e8678a09ac545f37f9f878009ff04c
[Archive and export .ipa] 2026-12-18T21:05:34.6961210Z Build description path: /Users/runner/Library/Developer/Xcode/DerivedData/PinTally-ffqgsyafrsflltaiabmzjraeanzv/Build/Intermediates.noindex/ArchiveIntermediates/PinTally/IntermediateBuildFilesPath/XCBuildData/78e8678a09ac545f37f9f878009ff04c.xcbuilddata
[Archive and export .ipa] 2026-12-18T21:05:34.7068990Z /Users/runner/work/og-test/og-test/ios/PinTally.xcodeproj: error: Provisioning profile "PinTally Watch App Store" doesn't include the Game Center capability. (in target 'PinTallyWatch' from project 'PinTally')
[Archive and export .ipa] 2026-12-18T21:05:34.7168040Z /Users/runner/work/og-test/og-test/ios/PinTally.xcodeproj: error: Provisioning profile "PinTally Watch App Store" doesn't include the com.apple.developer.game-center entitlement. (in target 'PinTallyWatch' from project 'PinTally')
[Archive and export .ipa] 2026-12-18T21:05:34.7264140Z ** ARCHIVE FAILED **
[Archive and export .ipa] 2026-12-18T21:05:34.7318750Z 
[Archive and export .ipa] 2026-12-18T21:05:34.7319760Z 
[Archive and export .ipa] 2026-12-18T21:05:34.7325520Z The following build commands failed:
[Archive and export .ipa] 2026-12-18T21:05:34.7328250Z 	Archiving project PinTally with scheme PinTally
[Archive and export .ipa] 2026-12-18T21:05:34.7330390Z (1 failure)
[Archive and export .ipa] 2026-12-18T21:05:35.3702410Z ##[error]Process completed with exit code 65.
``````

</details>
