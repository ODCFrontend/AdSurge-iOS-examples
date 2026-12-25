# AdSurge iOS Examples

Sample apps for the AdSurge iOS SDK, in Objective-C (`AdSurgeDemo/`) and Swift
(`AdSurgeDemo-Swift/`).

Starting from AdSurge iOS SDK 2.1.0, the SDK is distributed via Swift Package
Manager and CocoaPods is no longer supported. Both demos resolve the
`AdSurgeSDK` product from the Swift package
`https://github.com/ODCFrontend/adsurge-adn-ios.git` (up to next major version,
currently `2.1.0`).

## Setup

Open the demo project in Xcode. Xcode resolves the Swift package automatically;
no `pod install` step is required.

```bash
cd AdSurgeDemo        # or AdSurgeDemo-Swift
open AdSurgeDemo.xcodeproj
```

Wait for "Resolve Package Graph" to finish, then Build & Run (⌘R) in Xcode.

If the package is missing from the project, add it manually via
**File > Add Package Dependencies...** using the repository URL above and link
the `AdSurgeSDK` product to the app target.
