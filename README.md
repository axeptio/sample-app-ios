<img src="https://github.com/user-attachments/assets/5799ac86-5d77-4a9e-9bdf-36d40881a449" width="600" height="300"/>

# Axeptio iOS SDK Documentation

> **Status: LTS.** 2.5.2 is the long-term-support version of the legacy iOS SDK: it works, but known bugs are not always fixed and it gets no new features. Versions older than 2.5.2 are deprecated: upgrade at least to 2.5.2.
> For a new integration, or an app on iOS 17 or later, use the [native iOS SDK](https://github.com/axeptio/native-ios-sdk) ([integration guide](https://github.com/axeptio/headless-cmp-client/blob/master/docs/guides/native-ios.md)).

Welcome to the Axeptio iOS SDK Samples project. This repository provides a comprehensive guide on how to integrate the Axeptio iOS SDK into your mobile applications. It ships a single Swift module using Swift Package Manager, aligned with Axeptio iOS SDK `2.5.2`. Objective-C integration snippets throughout this README are kept as reference for Obj-C consumers, but there is no compiled Obj-C sample to run. Below you'll find detailed instructions and code examples to help you integrate and configure the SDK within your iOS app.

> **Upgrading from 2.2.x or earlier?** Read [Migrating to 2.5.2](#migrating-to-252) first. One change alters behaviour **without a compile error**: the consent banner is now shown to ATT-denied users by default.

## Table of Contents
0. [Migrating to 2.5.2](#migrating-to-252)
1. [GitHub Access Token Documentation](#github-access-token-documentation)
2. [Requirements](#requirements)
3. [SDK Version](#sdk-version)
4. [Clone the repository](#clone-the-repository)
5. [Adding the SDK](#adding-the-sdk)
   - [Using CocoaPods](#using-cocoapods)
   - [Using Swift Package Manager](#using-swift-package-manager)
6. [Initializing the SDK](#initializing-the-sdk)
   - [Swift](#swift)
   - [Objective-C](#objective-c)
7. [Widget Environment Configuration (SDK 2.1.0+)](#widget-environment-configuration-sdk-210)
8. [Cookie Duration Management (SDK 2.1.0+)](#cookie-duration-management-sdk-210)
9. [Set up the SDK UI](#set-up-the-sdk-ui)
   - [Swift](#swift)
   - [Objective-C](#objective-c)
     - [Issues with the Consent Popup (Objective-C)](#issues-with-the-consent-popup-objective-c)
   - [SwiftUI Integration](#swiftui-integration)
10. [Additional Configuration: Show Popup When Returning from Background](#additional-configuration-show-popup-when-returning-from-background)
11. [Axeptio SDK and App Tracking Transparency (ATT) Integration](#axeptio-sdk-and-app-tracking-transparency-att-integration)
   - [Swift Integration](#swift-integration)
   - [Objective-C Integration](#objective-c-integration)
   - [Handling Changes in ATT Settings](#handling-changes-in-att-settings)
12. [Responsibilities Mobile App vs SDK](#responsibilities-mobile-app-vs-sdk)
13. [Retrieving Stored Consents](#retrieving-stored-consents)
14. [Show Consent Popup on Demand](#show-consent-popup-on-demand)
15. [Clearing Consent from `UserDefaults`](#clearing-consent-from-userdefaults)
16. [Sharing Consent with Webviews](#sharing-consent-with-webviews)
    - [Conditions for a restore](#conditions-for-a-restore)
    - [App to Web](#app-to-web)
    - [Web to App](#web-to-app)
17. [TCF Vendor Management APIs](#tcf-vendor-management-apis)
    - [Available TCF Vendor APIs](#available-tcf-vendor-apis)
    - [Real-Time Vendor Consent Monitoring](#real-time-vendor-consent-monitoring)
    - [Debug and Troubleshooting](#debug-and-troubleshooting)
    - [Integration with IAB TCF Framework](#integration-with-iab-tcf-framework)
18. [Events Overview](#events-overview)
19. [Event Descriptions](#event-descriptions)
20. [Event source for KPI tracking](#event-source-for-kpi-tracking)
21. [Google Consent Mode v2 Integration with Axeptio SDK](#google-consent-mode-v2-integration-with-axeptio-sdk)
22. [Codeless consent forwarding to attribution partners](#codeless-consent-forwarding-to-attribution-partners)
23. [Diagnosing consent display in the field](#diagnosing-consent-display-in-the-field)
24. [Google AdMob Integration with Axeptio SDK](#google-admob-integration-with-axeptio-sdk)

<br><br>

## Migrating to 2.5.2

Everything below applies when moving from **2.2.x or earlier** to **2.5.0 and later**, including the LTS **2.5.2** (2.5.1 and 2.5.2 add no breaking change). There are **no source-breaking API changes** — every public symbol in 2.2.0 is present and unchanged in 2.5.0 and later, so your code keeps compiling. The changes that matter are behavioural.

### 1. The consent banner is now shown to ATT-denied users by default

This is the only change that can alter production behaviour **without a compile error**.

`allowPopupDisplayWithRejectedDeviceTrackingPermissions` changed its default from `false` to `true`. ATT and GDPR consent are legally independent — declining Apple's tracking prompt is not a refusal of cookie consent — so the SDK no longer suppresses the banner for users who denied ATT.

- **If you never call this method**, users who denied ATT will now see the consent banner where previously they did not.
- **To keep the old behaviour**, opt out explicitly:

```swift
Axeptio.shared.allowPopupDisplayWithRejectedDeviceTrackingPermissions(false)
```

ATT still gates what happens *after* consent: third-party signal forwarding, web analytics and in-app lifecycle analytics remain ATT-gated regardless of this flag.

### 2. Remove your own Google Consent Mode relay

If you forward consent to Firebase yourself, **delete that code**. Since 2.3.0 the SDK forwards Firebase consent itself, so keeping your relay sets every signal twice:

```swift
// DELETE THIS — the SDK now does it for you
axeptioEventListener.onGoogleConsentModeUpdate = { consents in
    Analytics.setConsent([...])
}
```

See [Codeless consent forwarding](#codeless-consent-forwarding-to-attribution-partners). The same applies to AppsFlyer, Adjust and Singular.

### 3. You can delete your `onPopupClosedEvent` watchdog

`onPopupClosedEvent` is now guaranteed to fire **at least once** after every `setupUI()` / `showConsentScreen()` call, including the paths where no popup is ever displayed (already consented, ATT denied, widget declined to show, presentation failure, JS error). Previously several of those paths returned silently, so integrators that gated their own UI on this callback could deadlock and defended themselves with a timeout. That workaround is no longer needed.

Coalescing rule: overlapping calls resolved by a *single* popup dismissal produce **one** callback; calls resolved by no-popup paths each produce their own.

### 4. Wire up `onError`

`onError` has existed since 2.2.0 but is easy to miss. As of 2.4.0 it is where webview load failures are reported — previously they failed silently — and where invalid configuration (empty `clientId` or `cookiesVersion`) surfaces.

```swift
axeptioEventListener.onError = { message in
    print("[Axeptio] SDK error: \(message)")
}
```

### 5. Behaviour you get for free

No action needed, but worth knowing when comparing against 2.2.x:

- `initialize()` and `setupUI()` are **idempotent** — duplicate calls are silent no-ops, and `setupUI()` only proceeds after a successful `initialize()`.
- A **10-second watchdog** bounds the wait on the consent widget, with one cache-bypassing retry.
- Vendor-consent maths corrected: legitimate interest now counts as consent on the summary tier, and unparseable vendor data fails closed. **Vendor counts your app displays may change.**
- A partial `IABTCF_*` payload no longer deletes stored consent, and a single unusable Google consent value no longer discards the whole update.
- `appendAxeptioTokenToURL` no longer appends duplicate query items when called repeatedly.

<br><br><br>

## GitHub Access Token Documentation
When setting up your project or accessing certain GitHub services, you may be prompted to create a GitHub Access Token. However, it's important to note that generating a GitHub access token requires a valid GitHub account and the enabling of two-factor authentication (2FA).

As a developer, you may not be immediately aware of these requirements, which could lead to confusion or authentication issues. To streamline the process, we recommend reviewing the official [GitHub Access Token Documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for detailed instructions on how to create a token. This guide will also clarify prerequisites such as the need for a validated GitHub account and the necessity of enabling 2FA.

By following these instructions, you'll be able to generate a GitHub Access Token smoothly, reducing any onboarding friction and avoiding potential authentication problems down the line.
<br><br><br>

## Requirements
The Axeptio iOS SDK is distributed as a pre-compiled binary package, delivered as an `XCFramework`. It supports iOS versions >= 15.

> **Note:** The SDK supports iOS 15+. The sample apps in this repository target iOS 18, so the Podfile and Xcode examples below use 18.0 as a sample-app setting — not an SDK requirement. If your app targets iOS 15 or later, keep your own deployment target instead of copying the sample target verbatim.

Before starting, make sure you have:

- iOS >= 15 (SDK minimum requirement; this sample app targets iOS 18)
- Xcode >= 16 (required for iOS 18 development)
- CocoaPods or Swift Package Manager for dependency management.

**Note:** Please be aware that it is not possible to test a custom banner without an active and valid Axeptio plan. A valid Axeptio plan is required to configure and preview custom consent banners during development.

Ensure the **following keys** are added to your `Info.plist` file to comply with app tracking and security policies:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>Your data will be used to deliver personalized ads to you.</string>
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```
<br><br><br>

## SDK Version

This sample app demonstrates the **Axeptio iOS SDK**. Current version: **2.5.2** (LTS).

For release notes and changelog, see:
- [SDK Releases](https://github.com/axeptio/axeptio-ios-sdk/releases)
- [Release Notes v2.5.2](https://github.com/axeptio/axeptio-ios-sdk/releases/tag/v2.5.2)
- [Release Notes v2.5.1](https://github.com/axeptio/axeptio-ios-sdk/releases/tag/v2.5.1)
- [Release Notes v2.5.0](https://github.com/axeptio/axeptio-ios-sdk/releases/tag/v2.5.0)
- [Release Notes v2.4.0](https://github.com/axeptio/axeptio-ios-sdk/releases/tag/v2.4.0)
- [Release Notes v2.3.0](https://github.com/axeptio/axeptio-ios-sdk/releases/tag/v2.3.0) — note the substance of the 2.3.0 line is documented in [v2.3.0-beta.2](https://github.com/axeptio/axeptio-ios-sdk/releases/tag/v2.3.0-beta.2)

> Release tags carry a `v` prefix from 2.3.0 onward (`v2.3.0`, `v2.4.0`, `v2.5.0`); earlier releases do not (`2.2.0`). Swift Package Manager normalizes this, so pinning `2.5.2` resolves tag `v2.5.2` correctly.

<br><br><br>
## Clone the Repository
To get started, clone the repository to your local machine:

```bash
git clone https://github.com/axeptio/sample-app-ios
```
<br><br><br>
## Adding the SDK
The package can be added to your project using either **CocoaPods** or **Swift Package Manager**. To install the LTS **2.5.2**, use [Swift Package Manager](#using-swift-package-manager): CocoaPods does not serve 2.5.2 yet (see below).

### Using CocoaPods
> **CocoaPods trunk stops at 2.5.1.** 2.5.2, the LTS, is not published on CocoaPods, and 2.5.1 is deprecated. The line below installs 2.5.1, not the LTS. To install 2.5.2, use [Swift Package Manager](#using-swift-package-manager). This section will give a CocoaPods line for 2.5.2 once that install path is settled.

If your project uses CocoaPods, you can add the Axeptio SDK by following these steps:
##### Prerequisites
- Xcode version 16 or later
- CocoaPods version compatible with XCFrameworks (latest version recommended), if you haven' already, install the latest version of [CocoaPods](https://guides.cocoapods.org/using/getting-started.html)
##### Steps
- Open your `Podfile` in the root directory of your project
```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '15.0'
use_frameworks!

target 'MyApp' do
  pod 'AxeptioIOSSDK', '~> 2.5.0'
end
```
- run the following command to install the dependency:
```bash
pod install
```

> `platform :ios, '15.0'` is the SDK's actual minimum. Set this to whatever your own app targets — this sample happens to target iOS 18, but that is a choice of the sample, not a requirement of the SDK.
>
> Pre-release versions (`2.3.0-beta.1`, etc.) are **not published to CocoaPods**, since CocoaPods does not support semver pre-release identifiers. Use Swift Package Manager to evaluate a beta.

### Using Swift Package Manager
To integrate the Axeptio iOS SDK into your Xcode project using Swift Package Manager, follow these steps:
##### Steps
- Open your Xcode project.
- In the **Project Navigator**, select your project
- Under the **PROJECT** section, navigate to the Package Dependencies tab
- Click the **+** button to add a new package dependency
- In the search bar, paste the following package URL: `https://github.com/axeptio/axeptio-ios-sdk`
- Select the **AxeptioIOSSDK** package from the list of available packages
- Choose a version rule — this sample pins **Exact Version `2.5.2`**
- Click Add Package.
- In the **Choose Package Products screen**, confirm the selection and click **Add Package** to complete the integration

Or declare it in a `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/axeptio/axeptio-ios-sdk.git", exact: "2.5.2")
]
```
<br><br><br>
## Initializing the SDK
To initialize the Axeptio SDK in your iOS project, import the `AxeptioSDK` module into your `AppDelegate` and initialize the SDK with the appropriate configuration.

### `widgetType` parameter

> **Note (v2.1.0+):** `initialize()` requires a `widgetType` parameter. Use `.production` for all production apps.

| Value | Description |
|---|---|
| `.production` | Loads the production Axeptio widget. **Use this in all production apps.** |
| `.staging` | Loads the staging widget (appends `?axeptio_next` to the URL). For pre-release testing only. |
| `.pullRequest` | Loads a PR-specific widget build. Use with the `widgetPR` parameter (PR number). |

### Swift

**In AppDelegate:**
```swift
import UIKit
import AxeptioSDK

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

        // Basic initialization
        Axeptio.shared.initialize(
            targetService: .publisherTcf,  // or .brands
            clientId: "your-client-id",
            cookiesVersion: "your-cookies-version"
        )

        return true
    }
}
```

**With a token, widget environment and cookie duration:**

Initialization is a **two-step** call. `configure(...)` supplies the optional token, PR hash and cookie-duration settings; `initialize(...)` then starts the SDK. Call `configure(...)` **before** `initialize(...)` — every parameter it takes has a default, so pass only what you need.

```swift
Axeptio.shared.configure(
    token: "your-token",                   // optional
    widgetPR: nil,                         // PR hash, required when widgetType is .pullRequest
    cookiesDurationDays: 190,              // Default: 190 days
    shouldUpdateCookiesDuration: false     // Default: false
)

Axeptio.shared.initialize(
    targetService: .publisherTcf,          // or .brands
    clientId: "your-client-id",
    cookiesVersion: "your-cookies-version",
    widgetType: .production                // .production, .staging, or .pullRequest
)
```

> Calling `initialize()` more than once is a safe no-op from 2.3.0 onward, and `setupUI()` only proceeds once `initialize()` has succeeded.

**Then in your ViewController:**
```swift
import UIKit
import AxeptioSDK

class ViewController: UIViewController, UITableViewDataSource {

    @IBOutlet weak var tableView: UITableView!

    override func viewDidLoad() {
        super.viewDidLoad()

        // Register the cell identifier for UserDefaultsCell
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: "UserDefaultsCell")

        // Call setupUI to show the consent popup when appropriate
        Axeptio.shared.setupUI()
    }

    // UITableViewDataSource methods
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return 1
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "UserDefaultsCell", for: indexPath)
        cell.textLabel?.text = "UserDefaults Button"
        return cell
    }
}
```

In your `AppDelegate`, initialize the SDK with `widgetType`:

```swift
import AxeptioSDK

// Production app (most common case)
Axeptio.shared.initialize(
    targetService: .brands,
    clientId: "<Your Client ID>",
    cookiesVersion: "<Your Cookies Version>",
    widgetType: .production
)

// Pre-release / staging testing
Axeptio.shared.initialize(
    targetService: .brands,
    clientId: "<Your Client ID>",
    cookiesVersion: "<Your Cookies Version>",
    widgetType: .staging
)

// PR-specific widget build
Axeptio.shared.initialize(
    targetService: .brands,
    clientId: "<Your Client ID>",
    cookiesVersion: "<Your Cookies Version>",
    widgetType: .pullRequest,
    widgetPR: "123"
)
```

### Objective-C
```objc
#import "AppDelegate.h"

@import AxeptioSDK;

@interface AppDelegate ()

@end

@implementation AppDelegate


- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    AxeptioService targetService = AxeptioServiceBrands; // or AxeptioServicePublisherTcf
    // Production app (most common case)
    [Axeptio.shared initializeWithTargetService:targetService
                                       clientId:@"<Your Client ID>"
                                 cookiesVersion:@"<Your Cookies Version>"
                                     widgetType:WidgetTypeProduction];

    return YES;
}
```

**Note:** SDK 2.1.0+ parameters (token, widgetType, widgetPR, cookiesDurationDays, shouldUpdateCookiesDuration) are available in the Swift API. To pass a token from your website, call `configure(token:)` from Swift, see [Web to App](#web-to-app). For Objective-C projects, refer to the SDK's Objective-C bridging headers for the complete API.
<br><br><br>

## Widget Environment Configuration (SDK 2.1.0+)

The SDK supports three widget environments for development and testing:

### Environment Types

- **Production** (`.production`) - Default production widget
- **Staging** (`.staging`) - Staging environment for testing
- **PR** (`.pr`) - Test specific PR deployments

### Usage Examples

**Production Environment (default):**
```swift
Axeptio.shared.initialize(
    targetService: .publisherTcf,
    clientId: "your-client-id",
    cookiesVersion: "your-version",
    widgetType: .production
)
```

**Staging Environment:**
```swift
Axeptio.shared.initialize(
    targetService: .publisherTcf,
    clientId: "your-client-id",
    cookiesVersion: "your-version",
    widgetType: .staging
)
```

**PR Environment (for testing specific changes):**
```swift
Axeptio.shared.initialize(
    targetService: .publisherTcf,
    clientId: "your-client-id",
    cookiesVersion: "your-version",
    widgetType: .pr,
    widgetPR: "59026e8d-b110-5452-afbe-6cb99c4e202a"  // PR hash/version
)
```

### When to Use Each Environment

- **Production**: Live apps in production
- **Staging**: Pre-release testing and QA
- **PR**: Testing specific widget changes before they're merged to production

## Cookie Duration Management (SDK 2.1.0+)

Control how long user consent choices persist.

### Configuration Options

**cookiesDurationDays** (default: 190 days)
- Sets the validity period for stored consent
- User will be prompted again when consent expires

**shouldUpdateCookiesDuration** (default: false)
- When `true`: Duration end date is updated each time consent is saved
- When `false`: Duration end date is set only once at first consent

### Usage Examples

**Default behavior (190 days, no updates):**
```swift
Axeptio.shared.initialize(
    targetService: .publisherTcf,
    clientId: "your-client-id",
    cookiesVersion: "your-version"
    // cookiesDurationDays: 190 (default)
    // shouldUpdateCookiesDuration: false (default)
)
```

**Custom duration (365 days):**
```swift
Axeptio.shared.initialize(
    targetService: .publisherTcf,
    clientId: "your-client-id",
    cookiesVersion: "your-version",
    cookiesDurationDays: 365
)
```

**Update duration on each consent save:**
```swift
Axeptio.shared.initialize(
    targetService: .publisherTcf,
    clientId: "your-client-id",
    cookiesVersion: "your-version",
    cookiesDurationDays: 190,
    shouldUpdateCookiesDuration: true  // Extends expiration on each consent save
)
```

### Checking Remaining Consent Days

```swift
if let remainingDays = Axeptio.shared.getRemainingDaysForConsent() {
    print("Consent expires in \(remainingDays) days")
} else {
    print("No consent stored or consent has expired")
}
```

<br><br><br>
## Set up the SDK UI
> **[!IMPORTANT]** The `setupUI` method should be invoked **only** from your main/entry `UIViewController`, typically once during the application launch. By calling this method, the consent notice and preference views will be displayed **only if necessary** and **once the SDK is fully initialized**.

In order to display the consent and preference views and interact with the user, ensure that the `setupUI` method is called from your main `UIViewController`. The consent popup and preferences management will be shown based on the SDK initialization and the user's consent requirements.

### Swift
```swift
import UIKit

import AxeptioSDK
​
class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        
        Axeptio.shared.setupUI()
    }
```
}

### Objective-C
```objc
#import "ViewController.h"
@import AxeptioSDK;

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Initialize the UI elements required for consent display
    [Axeptio.shared setupUI];  // Ensure that this is called from your main view controller
}

@end
```
#### Issues with the Consent Popup (Objective-C)
If the consent popup is not appearing as expected, follow these steps to troubleshoot and resolve the issue:

###### Ensure Correct SDK Initialization in AppDelegate:
Verify that the SDK is properly initialized in the `AppDelegate.m` file with the correct `clientId` and `cookiesVersion`
```objc
#import "AppDelegate.h"
@import AxeptioSDK;

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    AxeptioService targetService = AxeptioServiceBrands; // Or use AxeptioServicePublisherTcf if required

    // Initialize with the provided Client ID and Cookies Version
    [Axeptio.shared initializeWithTargetService:targetService
                                    clientId:@"<Your Client ID>"
                                cookiesVersion:@"<Your Cookies Version>"];

    return YES;
}

@end
```
##### Correctly Calling `setupUI` from Main `UIViewController`:
Ensure that the `setupUI` method is called from your main view controller (usually in `viewDidLoad` or a similar lifecycle method) to properly trigger the consent popup display.
```objc
#import "ViewController.h"
@import AxeptioSDK;

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Call setupUI to show the consent popup when appropriate
    [Axeptio.shared setupUI];  
}

@end
```

##### Check for Potential UI Blockers
If the consent popup is not showing, check if other views or modals are blocking it. Temporarily disable any other views that might interfere with the consent view to ensure it is not being hidden.

##### Verify Event Logging for Popup Request:
Add a logging statement to confirm that the SDK is triggering the popup:
```objc
[Axeptio.shared setupUI];
NSLog(@"Consent popup triggered successfully");
```
##### Ensure Proper Event Listeners are Set Up
If you are using event listeners to capture actions like the consent popup being closed, ensure that they are properly implemented and assigned.
```objc
AxeptioEventListener *axeptioEventListener = [[AxeptioEventListener alloc] init];
[axeptioEventListener setOnPopupClosedEvent:^{
    NSLog(@"Consent popup closed by the user");
}];
[Axeptio.shared setEventListener:axeptioEventListener];
```
##### SDK Version
Ensure that you are using the latest version of the Axeptio SDK. Outdated versions might contain bugs that affect the popup behavior.

### SwiftUI Integration

##### Create a UIViewController subclass to call `setupUI()`
To integrate the Axeptio SDK into a SwiftUI app, first, create a subclass of `UIViewController` to invoke the SDK's `setupUI()` method. This view controller will later be integrated into SwiftUI using `UIViewControllerRepresentable`.
```swift
import SwiftUI
import AxeptioSDK

// Custom UIViewController to handle the SDK UI
class AxeptioViewController: UIViewController {

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)

        // Call the setupUI method of the SDK to show the consent popup
        Axeptio.shared.setupUI()
    }
}
```

##### Create a `UIViewControllerRepresentable` struct
Next, create a struct that conforms to the `UIViewControllerRepresentable` protocol to integrate the custom `UIViewController` into the SwiftUI view hierarchy. This struct will allow you to display the `AxeptioViewController` as a SwiftUI view.
```swift
// Struct to integrate AxeptioViewController into SwiftUI
struct AxeptioView: UIViewControllerRepresentable {

    // Create the custom UIViewController
    func makeUIViewController(context: Context) -> some UIViewController {
        return AxeptioViewController()
    }

    // Required method, but not used in this case
    func updateUIViewController(_ uiViewController: UIViewControllerType, context: Context) {}
}
```
##### Connect with the AppDelegate using `UIApplicationDelegateAdaptor`
In SwiftUI, to properly set up the application and initialize the SDK, you'll need an entry point that implements the initialization logic in the `AppDelegate`. Use `UIApplicationDelegateAdaptor` to connect your `AppDelegate` to the SwiftUI app structure.
```swift
import SwiftUI
import AxeptioSDK

// AppDelegate that initializes the SDK
class AppDelegate: NSObject, UIApplicationDelegate {

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil) -> Bool {
        
        // Initialize the Axeptio SDK with the Client ID, cookies version, and widget type
        Axeptio.shared.initialize(
            targetService: .brands,
            clientId: "<Your Client ID>",
            cookiesVersion: "<Your Cookies Version>",
            widgetType: .production
        )

        return true
    }
}

// Main SwiftUI app structure
@main
struct YourSwiftUIApp: App {
    // Bind the AppDelegate to the SwiftUI app structure
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate

    var body: some Scene {
        WindowGroup {
            // Display the AxeptioView which contains the custom UIViewController
            AxeptioView()
        }
    }
}
```
By following these steps, the Axeptio SDK will be correctly integrated into a SwiftUI app, and the logic for displaying the consent popup will be handled inside `viewDidAppear()` within the custom `UIViewController`

##### Native SwiftUI API: `AxeptioStore` and `.axeptioConsent()`

The `UIViewControllerRepresentable` route above works, but the SDK also ships a **native SwiftUI API** that removes the UIKit bridging entirely.

Attach `.axeptioConsent()` to a view to host the consent screen, and observe `AxeptioStore` for consent state:

```swift
import SwiftUI
import AxeptioSDK

struct ContentView: View {
    @StateObject private var axeptio = AxeptioStore()

    var body: some View {
        VStack(spacing: 16) {
            Text("Consent saved: \(axeptio.consentSaved ? "Yes" : "No")")

            if let google = axeptio.googleConsentV2 {
                Text("Analytics: \(google.analyticsStorage.rawValue)")
                Text("Ad storage: \(google.adStorage.rawValue)")
            }

            Button("Show consent") { Axeptio.shared.showConsentScreen() }
            Button("Clear consent") { Axeptio.shared.clearConsent() }
        }
        .axeptioConsent()
    }
}
```

`AxeptioStore` is an `ObservableObject`, so the view updates automatically as consent changes — no event listener wiring required for UI state. You still call `Axeptio.shared.configure(...)` / `initialize(...)` at app start as shown above.

A runnable version of this lives in [`SwiftUISampleView.swift`](sampleSwift/sampleSwift/View/SwiftUISampleView.swift) in this repository.

<br><br><br>

## Additional Configuration Show Popup When Returning from Background
The `setDisplayPopUpOnEnterForeground` property was added to control whether the consent popup should automatically appear when the app returns from the background.
You can set this property after the SDK has been initialized.

#### Example Usage:
```swift
// Initialize the SDK as usual
Axeptio.shared.initialize(...)

// Configure the popup behavior when returning from background
Axeptio.shared.setDisplayPopUpOnEnterForeground(display: true)
```
#### Behavior:
- The user is in the main app that includes the SDK.
- The user switches to another app → the main app goes to the background.
- The user returns to the main app → the app comes back to the foreground.
- If `setDisplayPopUpOnEnterForeground = true`, the popup is displayed.
- If `setDisplayPopUpOnEnterForeground = false`, the popup is not displayed automatically.



<br><br><br>
## Axeptio SDK and App Tracking Transparency (ATT) Integration

Starting with iOS 14.5, Apple introduced the App Tracking Transparency (ATT) framework, which requires apps to request user consent before tracking their data across other apps and websites. The Axeptio SDK does **not** automatically handle ATT permission requests, and it is your responsibility to ask for user consent for tracking and manage how the Axeptio Consent Management Platform (CMP) interacts with the ATT permission.

This steps will show you how to:

- Request ATT permission.
- Display the Axeptio consent notice after the user has accepted the ATT permission.
- Handle cases where ATT permission is not requested or denied, and show the Axeptio CMP accordingly.

#### Overview

The Axeptio SDK does not ask for the user’s tracking permission using the ATT framework. It is your responsibility to request this permission, and the way in which the ATT framework and Axeptio CMP interact depends on your app's logic.

In this sample app (targeting iOS 18.0 and above), you must use the `ATTrackingManager.requestTrackingAuthorization` function to ask for tracking consent. Based on the user's response, you can choose to show the Axeptio consent notice.

#### Expected Flow:

1. **ATT Permission**: Show the ATT permission dialog if the iOS version is 14 or later.
2. **Axeptio Consent Notice**: Show the Axeptio consent notice if:
   - iOS version is >= 15.
   - The user accepts the ATT permission.
3. **Fallback**: If the ATT permission cannot be displayed (e.g., restricted, iOS < 14, or user denied permission), you can still show the Axeptio CMP.

## Swift Integration

Below is the complete Swift code to handle the ATT permission and initialize the Axeptio CMP.

#### Request ATT Permission and Show Axeptio CMP

```swift
import UIKit
import AppTrackingTransparency
import AxeptioSDK

class ViewController: UIViewController {

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        Task {
            await handleATTAndInitializeAxeptioCMP()
        }
    }

    private func handleATTAndInitializeAxeptioCMP() async {
        // ATT is always available since this sample app targets iOS 18+
        let status = await ATTrackingManager.requestTrackingAuthorization()
        let isAuthorized = (status == .authorized)
        initializeAxeptioCMPUI(granted: isAuthorized)
    }

    private func initializeAxeptioCMPUI(granted: Bool) {
        if granted {
            // Initialize Axeptio CMP UI if ATT permission is granted
            Axeptio.shared.setupUI()
        } else {
            // Handle case where user denies permission or ATT is restricted
            Axeptio.shared.setUserDeniedTracking(denied: true)
        }
    }
}
```
#### Key Points:
- `ATTrackingManager.requestTrackingAuthorization`: Requests permission for tracking and returns the status.
- `Axeptio.shared.setupUI()`: Initializes and shows the consent notice once ATT permission is granted.
- **Fallback Handling**: If ATT permission is denied or unavailable, the Axeptio CMP can still be initialized depending on your requirements (e.g., on iOS versions before 14).

#### This Sample App (iOS 18+):
- Since this sample app targets iOS 18+, ATT is always available.
- The app will request the ATT permission as it's always available.
- the user grants permission, you can show the Axeptio consent notice using `Axeptio.shared.setupUI()`.

## Objective-C Integration
For Objective-C, the implementation is quite similar. You’ll request ATT permission and initialize the Axeptio CMP based on the user's response.
#### Request ATT Permission and Show Axeptio CMP

```objc
#import <AppTrackingTransparency/AppTrackingTransparency.h>
@import AxeptioSDK;

@implementation ViewController

- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];
    
    // ATT is always available since we require iOS 18+
    [self requestTrackingAuthorization];
}

- (void)requestTrackingAuthorization {
    [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
        BOOL isAuthorized = (status == ATTrackingManagerAuthorizationStatusAuthorized);
        [self initializeAxeptioCMPUI:isAuthorized];
    }];
}

- (void)initializeAxeptioCMPUI:(BOOL)granted {
    if (granted) {
        // Initialize Axeptio CMP UI if ATT permission is granted
        [Axeptio.shared setupUI];
    } else {
        // Handle case where user denies permission or ATT is restricted
        [Axeptio.shared setUserDeniedTracking:false];
    }
}

@end
```
#### Key Points:
- `ATTrackingManager.requestTrackingAuthorizationWithCompletionHandler`: This method requests ATT permission and provides a callback with the status of the request.
- `Axeptio.shared.setupUI()`: This method initializes and shows the consent notice after the user has granted ATT permission.
- **Fallback Handling**: Similar to the Swift implementation, you can still show the Axeptio CMP even if the ATT permission is not granted or not available.

#### Importante Notes:
- **ATT Request Flow**: The ATT request must be shown at an appropriate time in your app flow, typically when the user first opens the app or at a point where they can make an informed decision.
- **This sample app (iOS 18+)**: Since the sample app targets iOS 18+, the ATT framework is always available, so the app always requests ATT permission.
- **Data Collection Disclosure**: Apple's App Store guidelines require you to disclose what data your app collects and how it uses it. Ensure your app’s privacy policy is up to date, and provide clear information on what data is being collected for tracking purposes.

#### Useful Links
- [Apple’s App Tracking Transparency Documentation](https://developer.apple.com/documentation/apptrackingtransparency)
- [Apple's App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

## Handling Changes in ATT Settings

The SDK introduces improved handling of the App Tracking Transparency (ATT) flow. This enhancement addresses an issue where, after modifying ATT permissions via iOS Settings, the “Reopen Cookie Banner” feature continued redirecting users to Settings instead of re-displaying the consent banner.

The SDK offers a new setup option to control whether the consent banner should be displayed even if ATT is denied on the device.

### Configuration Flag

```swift
Axeptio.shared.allowPopupDisplayWithRejectedDeviceTrackingPermissions(_ allow: Bool)
```

> ⚠️ **The default changed in 2.3.0: it is now `true`** (it was `false` in 2.2.x and earlier).
>
> ATT and GDPR consent are legally independent — declining Apple's tracking prompt is not a refusal of cookie consent — so the SDK no longer suppresses the consent banner for ATT-denied users.
>
> If you never call this method, **users who denied ATT now see the consent banner where previously they did not**. There is no compile error signalling this. To keep the previous behaviour, opt out explicitly:
>
> ```swift
> Axeptio.shared.allowPopupDisplayWithRejectedDeviceTrackingPermissions(false)
> ```

When set to `false`, the SDK suppresses the consent popup while ATT tracking is denied at the OS level. This is a method call, not a property, and must be called during the Axeptio SDK setup phase.

Whatever you choose here, ATT continues to gate what happens *after* consent: third-party signal forwarding, web analytics and in-app lifecycle analytics remain ATT-gated.

### Logic to Display the Consent Popup

To display the popup, the following conditions are evaluated:

| **Condition**                                | **Mandatory** | **Configurable** |
|----------------------------------------------|---------------|------------------|
| Network connectivity                         | Yes        | No            |
| Device ATT status is "Authorized"            | No         | Yes (via `allowPopupDisplayWithRejectedDeviceTrackingPermissions`, **default `true` since 2.3.0**) |

When the popup is suppressed because ATT was denied, the SDK records a `blocked_att` outcome in its decision log — see [Diagnosing consent display in the field](#diagnosing-consent-display-in-the-field).

## Behavior of the `_ax_app_att_denied` flag
- Set to `true` when ATT is denied on the device.
- Automatically removed from local storage when ATT is later enabled, ensuring the consent banner can be displayed again.

If the user initially denies ATT and later re-enables it in iOS Settings, the app will now detect the change. Based on the ` allowPopupDisplayWithRejectedDeviceTrackingPermissions`  flag, it can choose to show the consent popup again — instead of redirecting the user to Settings.


<br><br><br>
## Responsibilities Mobile App vs SDK

The integration of the Axeptio SDK into your mobile application involves clear delineation of responsibilities between the mobile app and the SDK itself. Below are the distinct roles for each in handling user consent and tracking.

#### **Mobile Application Responsibilities:**

1. **Managing App Tracking Transparency (ATT) Flow:**
   - The mobile app is responsible for initiating and managing the ATT authorization process on iOS 14.5 and later. This includes presenting the ATT request prompt at an appropriate time in the app's lifecycle.

2. **Controlling the Display Sequence of ATT and CMP:**
   - The app must determine the appropriate sequence for displaying the ATT prompt and the Axeptio consent management platform (CMP). Specifically, the app should request ATT consent before invoking the Axeptio CMP.

3. **Compliance with App Store Privacy Labels:**
   - The app must ensure accurate and up-to-date declarations of data collection practices according to Apple’s privacy label requirements, ensuring full transparency to users about data usage.

4. **Event Handling and User Consent Updates:**
   - The app is responsible for handling SDK events such as user consent actions. Based on these events, the app must adjust its behavior accordingly, ensuring that user consent is respected across sessions.

#### **Axeptio SDK Responsibilities:**

1. **Displaying the Consent Management Interface:**
   - The Axeptio SDK is responsible for rendering the user interface for the consent management platform (CMP) once triggered. It provides a customizable interface for users to give or revoke consent.

2. **Storing and Managing User Consent Choices:**
   - The SDK securely stores and manages user consent choices, maintaining a persistent record that can be referenced throughout the app's lifecycle.

3. **Sending Consent Status via APIs:**
   - The SDK facilitates communication of the user's consent status through APIs, allowing the app to be updated with the user’s preferences.

4. **No Implicit Handling of ATT Permissions:**
   - The Axeptio SDK does **not** manage the App Tracking Transparency (ATT) permission flow. It is the host app's responsibility to request and handle ATT permissions explicitly before displaying the consent management interface. The SDK functions only once the ATT permission is granted (or bypassed due to platform restrictions).
<br><br><br>
## Retrieving Stored Consents

To retrieve user consent preferences stored by the Axeptio SDK, you can access the data stored in the `UserDefaults`. The SDK automatically stores consent information in `UserDefaults`, making it accessible for the app to retrieve whenever necessary.

#### **Retrieving Consents in Swift:**

In Swift, you can access the stored consents by using the `UserDefaults` API. This allows you to query specific consent keys, such as the one you previously stored when the user made their choices.

```swift
let consent = UserDefaults.standard.object(forKey: "Key")
```
This will return the consent data associated with the provided key. Ensure that you know the specific key associated with the consent data you're trying to access.

#### **Retrieving Consents in Objective-C:**
In Objective-C, you can access the stored consents using the `NSUserDefaults` class. The following code demonstrates how to retrieve the consent data stored in `NSUserDefaults`:
```objc
id consent = [[NSUserDefaults standardUserDefaults] objectForKey:@"Key"];
```
This will return the consent information associated with the specified key.

For a more detailed breakdown of how the Axeptio SDK handles stored consent values, including cookie management and other privacy-related data, please refer to the [Axeptio SDK Documentation](https://support.axeptio.eu/hc/en-gb/articles/8558526367249-Does-Axeptio-deposit-cookies).
<br><br><br>
## Show Consent Popup on Demand

You can request the consent popup to be displayed programmatically at any point in your app’s lifecycle. This can be useful when you need to show the consent screen after a specific user action or event, rather than automatically when the app starts.
- This method will display the consent management platform (CMP) UI based on the user's current consent status.
- Make sure to trigger the consent popup at the appropriate moment to avoid interrupting the user experience.
- The consent popup can be triggered even after the app has been launched and after the consent has already been obtained, allowing you to ask for consent again if necessary.

#### Swift Implementation:
To trigger the consent popup on demand in Swift, you can call the `showConsentScreen()` method on the `Axeptio.shared` instance:

```swift
Axeptio.shared.showConsentScreen()
```
#### Objective-C Implementation

Similarly, in Objective-C, the same method can be invoked to show the consent screen on demand:
```objc
[Axeptio.shared showConsentScreen];
```
<br><br><br>
## Clearing Consent from `UserDefaults`

A method is provided to clear the stored consent information from `UserDefaults`. This allows you to reset the user's consent status and remove any previously stored preferences.
- This method will remove the stored consent data, which may include preferences or other consent-related information stored in UserDefaults.
- It's useful for scenarios where the user needs to update their consent choices or when you want to reset consent state for any other reason.
- Once consent is cleared, the app may re-prompt the user for consent based on the current configuration or flow.

#### Swift Implementation:
To clear the consent from `UserDefaults` in Swift, simply invoke the `clearConsent()` method on the shared `Axeptio` instance:

```swift
Axeptio.shared.clearConsent()
```
#### Objective-C Implementation:
Similarly, in Objective-C, you can call the clearConsent method on the shared Axeptio instance to remove the stored consent:
```objc
[Axeptio.shared clearConsent];
```
<br><br><br>
## Sharing Consent with Webviews

The SDK can share the user's consent with your website, in both directions. It works for both services, **Brands** (`.brands`) and **Publishers** (`.publisherTcf`): the SDK appends the token and sends the consent proof for either service.

The consent travels as a token in the `axeptio_token` URL parameter. The Axeptio widget on your website reads it and restores the consent saved in the app, so the banner does not show again.

### Conditions for a restore
A consent is restored only when all of these hold:
- **Same project:** the app's `clientId` is your website's project ID.
- **Same configuration:** the app's `cookiesVersion` names the cookie configuration your website loads. Two different configurations never match, even with the same token.
- **Production:** the app uses `widgetType: .production`. The public widget does not read consents saved from the staging or pull-request widget.
- **Not opt-out:** your website's consent mode is not `opt_out`. In that mode the widget does not restore from a token.

`Axeptio.shared.axeptioToken` is `nil` until the user saves a consent in the app.

### App to Web
#### Automatic Token Addition
`appendAxeptioTokenToURL(_:token:)` takes a `URL` and a non-optional token. It adds `axeptio_token`, and the `clientId` and `cookiesVersion` the SDK was initialized with. If the URL already carries these parameters, it replaces them and keeps the other ones.
```swift
if let url = URL(string: "https://www.example.com"),
   let token = Axeptio.shared.axeptioToken {
    let updatedURL = Axeptio.shared.appendAxeptioTokenToURL(url, token: token)
    // https://www.example.com?clientId=…&cookiesVersion=…&axeptio_token=…
    // Load updatedURL in your WKWebView or SFSafariViewController.
    print(updatedURL)
}
```

#### Manual Token Addition
You can also add the token yourself with `URLComponents`, using the `axeptioToken` and `keyAxeptioTokenQueryItem` properties. `axeptio_token` alone is enough for your website: its widget takes the project and the configuration from its own settings, not from the URL. Replace any `axeptio_token` the URL already carries, and keep its other query items:
```swift
if let token = Axeptio.shared.axeptioToken,
   var urlComponents = URLComponents(string: "https://www.example.com") {
    var queryItems = (urlComponents.queryItems ?? [])
        .filter { $0.name != Axeptio.shared.keyAxeptioTokenQueryItem }
    queryItems.append(URLQueryItem(name: Axeptio.shared.keyAxeptioTokenQueryItem, value: token))
    urlComponents.queryItems = queryItems
    let updatedURL = urlComponents.url
    print(updatedURL as Any)
}
```

### Web to App
Pass the token of your website's visitor to `configure(token:)`, before `initialize(...)`. The widget in the app then restores the consent given on the website. The conditions above apply.

Your website has to hand the token to the app, for example in a deep link. The Brands widget stores it as `$$token` in the `axeptio_cookies` cookie; the TCF widget stores it as `_ax_token` in `localStorage`.
```swift
func startAxeptio(tokenFromWebsite: String) {
    Axeptio.shared.configure(token: tokenFromWebsite)
    Axeptio.shared.initialize(
        targetService: .brands,              // or .publisherTcf
        clientId: "your-client-id",
        cookiesVersion: "your-cookies-version"
    )
}
```

> **Objective-C:** the `Axeptio` class is not exposed to Objective-C, so this section has Swift examples only.
<br><br><br>
## TCF Vendor Management APIs

The Axeptio SDK provides comprehensive APIs for managing vendor consent in TCF (Transparency and Consent Framework) mode. These APIs allow you to query individual vendor consent states, implement vendor-specific functionality, and maintain compliance with IAB TCF requirements.

#### When to Use TCF Vendor APIs

Use these APIs when your app needs to:
- Query consent status for specific advertising vendors
- Implement vendor-specific features or ad serving logic
- Build custom vendor management UI components
- Debug consent collection issues in TCF mode
- Ensure compliance with specific vendor requirements

### Available TCF Vendor APIs

#### 1. Get All Vendor Consents

Retrieve a complete dictionary of all vendor consent states.

##### Swift Implementation:
```swift
// Get all vendor consent states as a dictionary
let allVendorConsents = Axeptio.shared.getVendorConsents()

// Dictionary format: [vendorID: consentStatus]
// vendorID (Int): The IAB vendor ID
// consentStatus (Bool): true = consented, false = refused

for (vendorId, hasConsent) in allVendorConsents {
    print("Vendor \(vendorId): \(hasConsent ? "Consented" : "Refused")")
}

// Example usage for ad serving logic
if let googleVendorConsent = allVendorConsents[755] { // Google's vendor ID
    if googleVendorConsent {
        // Enable Google ads
        enableGoogleAds()
    } else {
        // Disable Google ads or show alternative content
        disableGoogleAds()
    }
}
```

##### Objective-C Implementation:
```objc
// Get all vendor consent states
NSDictionary<NSNumber *, NSNumber *> *allVendorConsents = [Axeptio.shared getVendorConsents];

// Iterate through all vendor consents
for (NSNumber *vendorId in allVendorConsents) {
    BOOL hasConsent = [allVendorConsents[vendorId] boolValue];
    NSLog(@"Vendor %@: %@", vendorId, hasConsent ? @"Consented" : @"Refused");
}

// Example usage for specific vendor
NSNumber *googleVendorId = @755; // Google's vendor ID
if (allVendorConsents[googleVendorId]) {
    BOOL googleConsent = [allVendorConsents[googleVendorId] boolValue];
    if (googleConsent) {
        // Enable Google services
        [self enableGoogleAds];
    } else {
        // Disable Google services
        [self disableGoogleAds];
    }
}
```

#### 2. Get Consented Vendors Only

Retrieve a list of vendor IDs that have been granted consent.

##### Swift Implementation:
```swift
// Get array of vendor IDs with consent granted
let consentedVendors = Axeptio.shared.getConsentedVendors()

print("Number of consented vendors: \(consentedVendors.count)")
print("Consented vendor IDs: \(consentedVendors)")

// Check if specific vendors are consented
let criticalVendors = [755, 32, 76] // Example vendor IDs
let consentedCriticalVendors = criticalVendors.filter { consentedVendors.contains($0) }

if consentedCriticalVendors.count == criticalVendors.count {
    print("All critical vendors have consent")
    enablePremiumFeatures()
} else {
    print("Missing consent from some critical vendors")
    enableBasicFeatures()
}
```

##### Objective-C Implementation:
```objc
// Get array of consented vendor IDs
NSArray<NSNumber *> *consentedVendors = [Axeptio.shared getConsentedVendors];

NSLog(@"Number of consented vendors: %lu", (unsigned long)consentedVendors.count);
NSLog(@"Consented vendor IDs: %@", consentedVendors);

// Check for specific vendors
NSArray<NSNumber *> *criticalVendors = @[@755, @32, @76]; // Example vendor IDs
NSMutableArray<NSNumber *> *consentedCriticalVendors = [[NSMutableArray alloc] init];

for (NSNumber *vendorId in criticalVendors) {
    if ([consentedVendors containsObject:vendorId]) {
        [consentedCriticalVendors addObject:vendorId];
    }
}

if (consentedCriticalVendors.count == criticalVendors.count) {
    NSLog(@"All critical vendors have consent");
    [self enablePremiumFeatures];
} else {
    NSLog(@"Missing consent from some critical vendors");
    [self enableBasicFeatures];
}
```

#### 3. Get Refused Vendors Only

Retrieve a list of vendor IDs that have been refused consent.

##### Swift Implementation:
```swift
// Get array of vendor IDs with consent refused
let refusedVendors = Axeptio.shared.getRefusedVendors()

print("Number of refused vendors: \(refusedVendors.count)")
print("Refused vendor IDs: \(refusedVendors)")

// Disable services for refused vendors
for vendorId in refusedVendors {
    disableVendorServices(vendorId: vendorId)
}

// Check if any essential vendors were refused
let essentialVendors = [755, 32] // Example essential vendor IDs
let refusedEssentialVendors = essentialVendors.filter { refusedVendors.contains($0) }

if !refusedEssentialVendors.isEmpty {
    print("Essential vendors were refused: \(refusedEssentialVendors)")
    showAlternativeContent()
}
```

##### Objective-C Implementation:
```objc
// Get array of refused vendor IDs
NSArray<NSNumber *> *refusedVendors = [Axeptio.shared getRefusedVendors];

NSLog(@"Number of refused vendors: %lu", (unsigned long)refusedVendors.count);
NSLog(@"Refused vendor IDs: %@", refusedVendors);

// Disable services for refused vendors
for (NSNumber *vendorId in refusedVendors) {
    [self disableVendorServicesWithVendorId:[vendorId integerValue]];
}

// Check for essential vendors
NSArray<NSNumber *> *essentialVendors = @[@755, @32]; // Example essential vendor IDs
NSMutableArray<NSNumber *> *refusedEssentialVendors = [[NSMutableArray alloc] init];

for (NSNumber *vendorId in essentialVendors) {
    if ([refusedVendors containsObject:vendorId]) {
        [refusedEssentialVendors addObject:vendorId];
    }
}

if (refusedEssentialVendors.count > 0) {
    NSLog(@"Essential vendors were refused: %@", refusedEssentialVendors);
    [self showAlternativeContent];
}
```

#### 4. Check Individual Vendor Consent

Check consent status for a specific vendor ID.

##### Swift Implementation:
```swift
// Check consent for specific vendor
let vendorId = 755 // Example: Google's vendor ID
let isConsented = Axeptio.shared.isVendorConsented(vendorId)

if isConsented {
    print("Vendor \(vendorId) has consent")
    enableVendorServices(vendorId: vendorId)
} else {
    print("Vendor \(vendorId) was refused or not found")
    disableVendorServices(vendorId: vendorId)
}

// Example usage in ad loading logic
func loadAdsForVendor(_ vendorId: Int) {
    guard Axeptio.shared.isVendorConsented(vendorId) else {
        print("Cannot load ads - vendor \(vendorId) consent denied")
        return
    }
    
    // Proceed with ad loading
    loadVendorAds(vendorId: vendorId)
}

// Check multiple vendors efficiently
let vendorsToCheck = [755, 32, 76, 81] // Multiple vendor IDs
for vendorId in vendorsToCheck {
    let hasConsent = Axeptio.shared.isVendorConsented(vendorId)
    print("Vendor \(vendorId): \(hasConsent ? "Consented" : "Refused")")
}
```

##### Objective-C Implementation:
```objc
// Check consent for specific vendor
NSInteger vendorId = 755; // Example: Google's vendor ID
BOOL isConsented = [Axeptio.shared isVendorConsented:vendorId];

if (isConsented) {
    NSLog(@"Vendor %ld has consent", (long)vendorId);
    [self enableVendorServicesWithVendorId:vendorId];
} else {
    NSLog(@"Vendor %ld was refused or not found", (long)vendorId);
    [self disableVendorServicesWithVendorId:vendorId];
}

// Example usage in ad loading logic
- (void)loadAdsForVendor:(NSInteger)vendorId {
    if (![Axeptio.shared isVendorConsented:vendorId]) {
        NSLog(@"Cannot load ads - vendor %ld consent denied", (long)vendorId);
        return;
    }
    
    // Proceed with ad loading
    [self loadVendorAdsWithVendorId:vendorId];
}

// Check multiple vendors
NSArray<NSNumber *> *vendorsToCheck = @[@755, @32, @76, @81]; // Multiple vendor IDs
for (NSNumber *vendorNumber in vendorsToCheck) {
    NSInteger vendorId = [vendorNumber integerValue];
    BOOL hasConsent = [Axeptio.shared isVendorConsented:vendorId];
    NSLog(@"Vendor %ld: %@", (long)vendorId, hasConsent ? @"Consented" : @"Refused");
}
```

### Real-Time Vendor Consent Monitoring

Monitor vendor consent changes by combining the TCF APIs with event listeners:

#### Swift Implementation:
```swift
// Set up event listener for consent changes
let eventListener = AxeptioEventListener()

eventListener.onConsentChanged = { [weak self] in
    // Refresh vendor consent states when user changes preferences
    self?.updateVendorBasedFeatures()
}

eventListener.onPopupClosedEvent = { [weak self] in
    // Update UI or services after popup is closed
    self?.refreshVendorStates()
}

Axeptio.shared.setEventListener(eventListener)

func updateVendorBasedFeatures() {
    let consentedVendors = Axeptio.shared.getConsentedVendors()
    
    // Update ad serving
    updateAdConfiguration(consentedVendors: consentedVendors)
    
    // Update analytics
    updateAnalyticsVendors(consentedVendors: consentedVendors)
    
    // Update UI elements
    updateVendorBasedUI(consentedVendors: consentedVendors)
}
```

#### Objective-C Implementation:
```objc
// Set up event listener for consent changes
AxeptioEventListener *eventListener = [[AxeptioEventListener alloc] init];

[eventListener setOnConsentChanged:^{
    // Refresh vendor consent states when user changes preferences
    [self updateVendorBasedFeatures];
}];

[eventListener setOnPopupClosedEvent:^{
    // Update UI or services after popup is closed
    [self refreshVendorStates];
}];

[Axeptio.shared setEventListener:eventListener];

- (void)updateVendorBasedFeatures {
    NSArray<NSNumber *> *consentedVendors = [Axeptio.shared getConsentedVendors];
    
    // Update ad serving
    [self updateAdConfigurationWithConsentedVendors:consentedVendors];
    
    // Update analytics
    [self updateAnalyticsVendorsWithConsentedVendors:consentedVendors];
    
    // Update UI elements
    [self updateVendorBasedUIWithConsentedVendors:consentedVendors];
}
```

### Debug and Troubleshooting

#### Using Debug Information API

```swift
// Get detailed consent debug information
let debugInfo = Axeptio.shared.getConsentDebugInfo(preferenceKey: nil)
print("Consent Debug Info: \(debugInfo)")

// Get debug info for specific preference
let specificDebugInfo = Axeptio.shared.getConsentDebugInfo(preferenceKey: "IABTCF_VendorConsents")
print("Vendor Consents Debug: \(specificDebugInfo)")
```

#### Common Issues and Solutions

1. **Vendor Count Mismatch**: If the number of consented + refused vendors doesn't match the total, check for:
   - Timing issues during consent processing
   - Vendors that haven't been explicitly consented or refused
   - Edge cases in vendor ID ranges

2. **Missing Vendor Consent**: If a vendor appears in `getVendorConsents()` but not in `getConsentedVendors()` or `getRefusedVendors()`:
   - Verify the vendor is part of your TCF configuration
   - Check if consent was collected properly
   - Review the TCF string data in UserDefaults

3. **Performance Considerations**:
   - Cache vendor consent states when possible
   - Use `isVendorConsented()` for single vendor checks
   - Monitor consent changes with event listeners rather than polling

### Integration with IAB TCF Framework

The vendor APIs work with standard IAB TCF data stored in UserDefaults:

```swift
// Access raw TCF data for advanced use cases
let tcfString = UserDefaults.standard.string(forKey: "IABTCF_TCString")
let vendorConsents = UserDefaults.standard.string(forKey: "IABTCF_VendorConsents")
let vendorLegitimateInterests = UserDefaults.standard.string(forKey: "IABTCF_VendorLegitimateInterests")

// The Axeptio APIs provide a higher-level interface to this data
// But you can access the raw data when needed for compliance reporting
```

For a complete implementation example with UI, debugging, and real-time monitoring, refer to the `VendorConsentViewController.swift` in the sample application.

<br><br><br>
### SDK Events - Handling User Consent and Tracking

The Axeptio SDK provides various events to notify your application when the user interacts with the consent management platform (CMP). By subscribing to these events, you can track consent status changes, consent popup visibility, and updates to Google Consent Mode. This section explains how to subscribe to and handle these events.
<br><br><br>
## Events Overview

#### Available Events
1. **onPopupClosedEvent**  
   This event is triggered when the consent popup is closed. You can use this event to perform actions after the consent popup is dismissed, such as storing consent status or updating app behavior based on user preferences.

2. **onConsentChanged**  
   This event is triggered when the user gives or updates their consent. It allows you to handle the changes in user consent status, enabling you to take appropriate actions in your app.

3. **onGoogleConsentModeUpdate**  
   This event is triggered when the Google Consent V2 status is updated. It allows you to react to changes in Google’s consent mode, which can affect tracking behaviors and user data processing preferences.

### Using AxeptioEventListener to Subscribe to Events

#### Swift Integration

To handle events in Swift, you need to create an `AxeptioEventListener` instance and set event handlers for the desired events.

```swift
let axeptioEventListener = AxeptioEventListener()

// Handle popup closed event
axeptioEventListener.onPopupClosedEvent = {
    // Actions to take when the consent popup is closed
    // Retrieve consents from UserDefaults
    // Check user preferences
    // Run external processes or services based on user consents
}

// Handle consent changed event
axeptioEventListener.onConsentChanged = {
    // Actions to take when the user consent status changes
    // For example, trigger analytics, update UI, or change app behavior
}

// Handle Google Consent Mode update event
axeptioEventListener.onGoogleConsentModeUpdate = { consents in
    // Actions to take when the Google Consent V2 status is updated
    // Example: Update tracking configuration based on new consent mode status
}

Axeptio.shared.setEventListener(axeptioEventListener)
```

#### Objective-C Integration
For Objective-C, you can set up the `AxeptioEventListener` and subscribe to the events similarly.
```objc
AxeptioEventListener *axeptioEventListener = [[AxeptioEventListener alloc] init];

// Handle popup closed event
[axeptioEventListener setOnPopupClosedEvent:^{
    // Actions to take when the consent popup is closed
    // For example, store consent data or update app behavior
}];

// Handle consent changed event
[axeptioEventListener setOnConsentChanged:^{
    // Actions to take when the user changes their consent
    // Example: Update app functionality based on new consent status
}];

// Handle Google Consent Mode update event
[axeptioEventListener setOnGoogleConsentModeUpdate:^(GoogleConsentV2 *consents) {
    // Actions to take when the Google Consent V2 status is updated
    // Example: Adjust app tracking based on Google's updated consent mode
}];

[Axeptio.shared setEventListener:axeptioEventListener];
```
<br><br><br>
## Event Descriptions

#### `onPopupClosedEvent`
- **Description**: This event is triggered when the consent popup is closed, either by the user granting or denying consent.
- **Use Case**: You can use this event to perform any actions after the user has seen or interacted with the consent popup, such as storing consent preferences, updating the UI, or triggering other processes based on user consent.

#### `onConsentChanged`
- **Description**: This event is triggered when a user’s consent changes. This could happen when a user grants or revokes consent, or updates their consent preferences.
- **Use Case**: You can use this event to track changes in user consent status, update app behavior based on new consent, or trigger specific services according to user preferences.

#### `onGoogleConsentModeUpdate`
- **Description**: This event is triggered when the Google Consent Mode is updated. It provides information on how Google’s consent management framework has changed, such as when a user grants or withdraws consent for Google’s tracking technologies.
- **Use Case**: If your app integrates with Google services (e.g., Google Analytics or AdSense), you can use this event to update your tracking configuration or handle user data processing preferences according to Google’s consent mode.

### Event Handling Best Practices

#### Popup Visibility
Ensure that the consent popup is shown at an appropriate time to avoid interrupting the user experience. Use `onPopupClosedEvent` to determine when the user has seen or interacted with the consent popup, and avoid displaying it again unnecessarily.

#### User Consent Flow
Consider how the `onConsentChanged` event integrates into your app’s data processing workflow. Ensure that your app adapts its behavior according to the user’s preferences, such as enabling/disabling tracking or collecting personal data.

#### Google Consent Mode
Use the `onGoogleConsentModeUpdate` event to monitor and respond to changes in Google’s consent status. This ensures that your app aligns with Google’s tracking and data collection policies based on the user’s consent.

By using `AxeptioEventListener` to listen for consent-related events, you can effectively manage user consent in your app, ensure compliance with privacy regulations, and improve the user experience. The SDK triggers these events based on user actions, so you can tailor your app’s functionality to respect the user’s consent preferences.

### Event Handling with the Axeptio SDK

Integrating Axeptio into your iOS app includes managing user consent and cookie configuration events. To facilitate this, the Axeptio SDK triggers events that can be received by the host app. In this section, we'll explore how to receive and manage these events, including options for handling them via callbacks, publishers (using Combine), and delegates.

#### Event Types

Some of the events Axeptio can send include:

- **app:cookies:ready**: Indicates that the SDK is ready to manage consent for cookies, with a payload describing the current state (e.g., whether the CMP is visible or not).

  Example payload:
```json
  {
    "name": "app:cookies:ready",
    "payload": "{\"showCmp\":false,\"reason\":\"The subscription does not allow the use of the SDK app mode\"}"
  }
 ```
These events are sent by the system to notify the host app that the user has interacted with the consent system or that an action related to consent has been completed.
<br><br><br>

## Event source for KPI tracking
To ensure proper KPI attribution in the back office, the App SDK now adds a specific `event_source` value when emitting TCF events from the WebView.

- `sdk-app-tcf` → Used when TCF is loaded in a mobile app (via WebView)
- `sdk-web-tcf` → Used when TCF is loaded on a website
- `sdk-app-brands` → Used when the brands widget is loaded in an app
- `sdk-web` → Used for regular brands on the web

This change ensures that events triggered from the App SDK are not incorrectly counted under Web KPIs.

No additional configuration is needed on your side if you are using the official SDK integration.

<br><br><br>
## Google Consent Mode v2 Integration with Axeptio SDK

This steps explains how to integrate Google Consent Mode v2 with the Axeptio SDK for managing user consent within your iOS application. It covers Firebase Analytics integration and provides code examples in both Swift and Objective-C.

#### Prerequisites

Before starting the integration, ensure that:

- Firebase Analytics is already added to your iOS project.
  - [Firebase Analytics SDK Documentation](https://firebase.google.com/docs/analytics)
  
- You have integrated the [Axeptio SDK](https://www.axeptio.eu/en/).
  - [Axeptio SDK Documentation](https://support.axeptio.eu/hc/en-gb)

#### Overview

When user consent is collected through your Consent Management Platform (CMP), the Axeptio SDK triggers the necessary events and updates Firebase Analytics' consent states accordingly. This ensures that your app remains compliant with privacy regulations, especially when using services like Google Analytics or AdSense.

The integration allows the app to send consent preferences to both Google and Firebase systems. The Google Consent Mode is updated whenever the user modifies their consent preferences via the CMP, and this information is sent to Firebase for analytics tracking.

#### Since SDK 2.3.0 this is automatic — do not write the relay yourself

The SDK forwards Google Consent Mode v2 signals to Firebase Analytics **on your behalf**. It detects `FIRAnalytics` through the Objective-C runtime and calls `setConsent` itself whenever consent changes, and replays stored consent at `initialize()`.

**You do not need an `onGoogleConsentModeUpdate` handler for Firebase.** If you are upgrading from 2.2.x or earlier and already have one, **delete it** — otherwise every signal is set twice, once by the SDK and once by your code.

All you need is a Firebase Analytics integration that is actually referenced by your app:

```swift
import FirebaseCore
import FirebaseAnalytics

FirebaseApp.configure()
// Required: FIRAnalytics ships in the static GoogleAppMeasurement archive and is only
// realized once your app references Firebase Analytics. FirebaseApp.configure() and the
// import alone are not enough for the SDK's runtime lookup to find it.
Analytics.setAnalyticsCollectionEnabled(true)
```

The SDK also sets the `IABTCF_EnableAdvertiserConsentMode` key in `UserDefaults` to `true` once the user has consented to advertising data collection.

#### Reading the consent values yourself

`onGoogleConsentModeUpdate` still exists, and remains useful for **observing** consent — driving your own UI, logging, or forwarding to a system the SDK does not know about. Just don't use it to relay to Firebase:

```swift
axeptioEventListener.onGoogleConsentModeUpdate = { consents in
    print("analyticsStorage: \(consents.analyticsStorage)")
    print("adStorage: \(consents.adStorage)")
    print("adUserData: \(consents.adUserData)")
    print("adPersonalization: \(consents.adPersonalization)")
}
```

Each value is a `GoogleConsentStatus` (`.granted` / `.denied`). From 2.3.0 the SDK decodes these defensively: each key degrades independently and fails closed to `.denied`, so one malformed value no longer discards the entire consent update.

#### Explanation of Consent Types

- **Analytics Storage**: Consent for storing analytics data.
- **Ad Storage**: Consent for storing advertising-related data.
- **Ad User Data**: Consent for processing user data for ads.
- **Ad Personalization**: Consent for personalizing ads based on user data.

The `GoogleConsentStatus` enum defines whether consent is granted (`.granted`) or denied (`.denied`). This mapping ensures that Firebase Analytics is aware of user preferences for analytics and ads storage.

#### Event Handling Best Practices

##### 1. **Popup Visibility**
Ensure that the consent popup is shown at the appropriate time in your app's flow to avoid disrupting the user experience. The `onPopupClosedEvent` will notify you once the user has interacted with the consent popup, whether they grant or deny consent.

##### 2. **User Consent Flow**
Track changes in user consent preferences with the `onConsentChanged` event. This allows your app to react dynamically to changes and adjust its data collection and processing accordingly.

##### 3. **Google Consent Mode Updates**
The `onGoogleConsentModeUpdate` event informs you of changes in Google's consent status. Since 2.3.0 the SDK already forwards these to Firebase Analytics for you, so treat this event as **observational** — use it to drive your own UI or logging, not to call `Analytics.setConsent` a second time.

##### 4. **Compliance with Privacy Regulations**
By integrating Google Consent Mode and Firebase Analytics, you are ensuring that your app complies with privacy regulations like the GDPR and CCPA. Both systems will respect the user’s preferences, ensuring data is only processed in accordance with the user’s consent.

Integrating Google Consent Mode v2 with the Axeptio SDK provides a seamless way to manage user consent preferences across both Google and Firebase systems. Because the SDK performs the Firebase forwarding itself, your app stays compliant without maintaining any consent-mapping code of its own.
<br><br><br>

## Codeless consent forwarding to attribution partners

Since SDK 2.3.0, the Axeptio SDK forwards consent signals to supported attribution and analytics partners **automatically**. This is the foundation of Axeptio's Google **App Excellence** / App Attribution Partner (AAP) support.

### Supported partners

| Partner | Detected class | What is forwarded |
|---|---|---|
| Firebase Analytics | `FIRAnalytics` | All four Google Consent Mode v2 signals |
| AppsFlyer | `AppsFlyerLib` | Consent payload for attribution |
| Adjust | `Adjust` | Consent signals on the Adjust 5.x init selector |
| Singular | `Singular` | Consent payload for attribution |

### What you have to do

**Nothing beyond linking the partner SDK.** There is no Axeptio API to call, no registration step and no mapping code.

The SDK looks each partner class up at runtime (`NSClassFromString`) behind a method-signature guard. If the partner SDK is not linked into your app, the forwarder is a **safe no-op** — there is no crash, no warning and no runtime cost. If it is linked, consent is forwarded on every change and replayed at `initialize()` so a partner SDK that starts later still receives the stored decision.

> **Important when upgrading:** if you already forward consent to any of these partners from your own code, remove it. The SDK now does it too, so keeping your version sets consent twice. From 2.4.0 the SDK additionally de-duplicates, so unchanged consent is not re-forwarded.

### Caveat for Firebase

Firebase is the one partner needing a nudge, because `FIRAnalytics` lives in a static archive and is only realized once your app references Firebase Analytics. Add the reference shown in [Google Consent Mode v2](#google-consent-mode-v2-integration-with-axeptio-sdk).

### Web view continuity

Consent also follows the user into web content. The SDK injects the stored Google Consent Mode v2 state into the consent web view as `window.axeptioGoogleConsent` using a `WKUserScript` at `.atDocumentStart`, so web-side tags see the same decision as native code without a round trip. To carry consent into **your own** web views, see [Sharing Consent with Webviews](#sharing-consent-with-webviews).

> This sample app deliberately does **not** bundle AppsFlyer, Adjust or Singular — they would add heavy third-party dependencies and require partner credentials to exercise. Firebase is included because the sample already demonstrates Google Consent Mode v2.

<br><br><br>

## Diagnosing consent display in the field

"The banner didn't show" is the hardest class of report to act on, because by the time it is reported the moment has passed. Since 2.3.0 the SDK writes one structured line per display decision, which you can pull from a user's device without a debugger attached.

Each line is logged at `.notice` level with `.public` privacy, contains **no personal data**, and is tagged `AXEPTIO_CMP_DECISION`.

### Reading the log

From a connected device or simulator:

```bash
log stream --predicate 'eventMessage CONTAINS "AXEPTIO_CMP_DECISION"'
```

From a sysdiagnose a customer sent you:

```bash
log show --predicate 'eventMessage CONTAINS "AXEPTIO_CMP_DECISION"' --last 1h
```

### What the outcomes mean

The decision codes are stable, so they are safe to grep for and to quote in a support ticket. The ones you will see most often:

| Outcome | Meaning |
|---|---|
| `presented` | The consent screen was shown |
| `blocked_att` | Suppressed because ATT was denied — see [Migrating to 2.5.2](#migrating-to-252), this is now off by default |
| `widget_declined` | The widget itself decided no consent was needed (e.g. consent already valid) |
| `present_failed_busy` | Another view controller was already being presented; the SDK retries |
| `load_failed` | The consent web view failed to load — also surfaced via `onError` |
| `watchdog_boot_timeout` | The widget did not become ready within the 10-second budget |

<br><br><br>

## Google AdMob Integration with Axeptio SDK
This steps explains how to integrate Google AdMob with the Axeptio SDK in your iOS app to manage user consent and comply with privacy regulations like GDPR and CCPA.

#### Prerequisites

Before you begin, ensure that you have the following:
1. **Axeptio SDK** integrated into your iOS project (refer to the [Axeptio SDK Documentation](https://developer.axeptio.eu/docs/sdk/)).
2. **Google AdMob SDK** integrated into your project (refer to the [Google AdMob SDK Documentation](https://developers.google.com/admob/ios/quick-start)).
3. **Firebase Analytics SDK** integrated into your project (optional but recommended for tracking consent across both platforms).

##### Step 1: Add Google AdMob to Your iOS Project

Follow the instructions from the [Google AdMob SDK Documentation](https://developers.google.com/admob/ios/quick-start) to integrate AdMob into your app.

- Use **CocoaPods** to install AdMob:

```ruby
pod 'Google-Mobile-Ads-SDK'
```
##### Step 2: Integrate Google Consent Mode with Axeptio SDK
To comply with user consent for ad serving, you must listen for consent updates through the Axeptio SDK and pass the consent status to **AdMob**.
###### 2.1. Enable Consent Mode for Google Ads
When the user grants consent through the Axeptio SDK, the `onGoogleConsentModeUpdate` event will be triggered. You need to map the consent information to AdMob's consent system.

Axeptio provides a callback for consent updates which you can use to manage AdMob consent.
###### 2.2 Listen for Google Consent Mode Updates
In your app, set up an event listener to capture the consent updates and propagate them to AdMob.
###### Swift
```swift
import GoogleMobileAds
import AxeptioSDK

// Set up event listener
let axeptioEventListener = AxeptioEventListener()
axeptioEventListener.onGoogleConsentModeUpdate = { consents in
    // Map Axeptio consent data to Google AdMob consent settings
    let adConsent = GADConsentStatus.granted
    if consents.adStorage == .denied {
        adConsent = .denied
    }

    // Update AdMob consent information
    GADMobileAds.sharedInstance().requestConfiguration.tag(forUnderAgeOfConsent: adConsent)

    // Optionally, trigger other actions based on consent status
}

Axeptio.shared.setEventListener(axeptioEventListener)
```
###### Objective-C
```objc
#import <GoogleMobileAds/GoogleMobileAds.h>
#import <Axeptio/Axeptio.h>

// Set up event listener
AxeptioEventListener *axeptioEventListener = [[AxeptioEventListener alloc] init];
[axeptioEventListener setOnGoogleConsentModeUpdate:^(GoogleConsentV2 *consents) {
    // Map Axeptio consent data to Google AdMob consent settings
    GADConsentStatus adConsent = GADConsentStatusGranted;
    if (consents.adStorage == GoogleConsentStatusDenied) {
        adConsent = GADConsentStatusDenied;
    }

    // Update AdMob consent information
    [[GADMobileAds sharedInstance].requestConfiguration setTagForUnderAgeOfConsent:adConsent];

    // Optionally, trigger other actions based on consent status
}];

[Axeptio.shared setEventListener:axeptioEventListener];
```
##### 2.3 Handle User Consent for Personalized Ads
Google AdMob provides a setting to handle whether personalized ads can be shown. You can use the `onGoogleConsentModeUpdate` event to manage this setting.

###### Swift
```swift
axeptioEventListener.onGoogleConsentModeUpdate = { consents in
    // Check if personalized ads are allowed
    let adPersonalizationConsent = consents.adPersonalization == .granted ? GADConsentStatusGranted : GADConsentStatusDenied
    GADMobileAds.sharedInstance().requestConfiguration.tagForUnderAgeOfConsent(adPersonalizationConsent)
}
```

###### Objective-C
```objc
[axeptioEventListener setOnGoogleConsentModeUpdate:^(GoogleConsentV2 *consents) {
    // Check if personalized ads are allowed
    GADConsentStatus adPersonalizationConsent = consents.adPersonalization == GoogleConsentStatusGranted ? GADConsentStatusGranted : GADConsentStatusDenied;
    [[GADMobileAds sharedInstance].requestConfiguration setTagForUnderAgeOfConsent:adPersonalizationConsent];
}];
```
##### 2.4. Sync with Firebase Analytics (Optional)
If you're using Firebase Analytics to track user consent and activities, make sure you sync the Google Consent Mode with Firebase Analytics as well.
###### Swift
```swift
axeptioEventListener.onGoogleConsentModeUpdate = { consents in
    Analytics.setConsent([
        .analyticsStorage: consents.analyticsStorage == GoogleConsentStatus.granted ? ConsentStatus.granted : ConsentStatus.denied,
        .adStorage: consents.adStorage == GoogleConsentStatus.denied ? ConsentStatus.granted : ConsentStatus.denied,
        .adUserData: consents.adUserData == GoogleConsentStatus.denied ? ConsentStatus.granted : ConsentStatus.denied,
        .adPersonalization: consents.adPersonalization == GoogleConsentStatus.denied ? ConsentStatus.granted : ConsentStatus.denied
    ])
}
```
###### Objective-C
```objc
[axeptioEventListener setOnGoogleConsentModeUpdate:^(GoogleConsentV2 *consents) {
    [FIRAnalytics setConsent:@{
        FIRConsentTypeAnalyticsStorage : [consents analyticsStorage] ? FIRConsentStatusGranted : FIRConsentStatusDenied,
        FIRConsentTypeAdStorage : [consents adStorage] ? FIRConsentStatusGranted : FIRConsentStatusDenied,
        FIRConsentTypeAdUserData : [consents adUserData] ? FIRConsentStatusGranted : FIRConsentStatusDenied,
        FIRConsentTypeAdPersonalization : [consents adPersonalization] ? FIRConsentStatusGranted : FIRConsentStatusDenied
    }];
}];
```
#### Step 3: Handle Consent Changes and Popup Visibility
To ensure a smooth user experience and proper handling of consent status, you need to listen for consent changes and update AdMob settings accordingly.

- **onPopupClosedEvent**: Use this event to check the user's final consent choice.
- **onConsentChanged**: React to changes in user consent dynamically.

##### Event Handling Best Practices
- **1. Popup Visibility**
Ensure that the consent popup is shown at the appropriate time in your app’s flow to avoid disrupting the user experience. The `onPopupClosedEvent` will notify you once the user has interacted with the consent popup, whether they grant or deny consent.

- **2. User Consent Flow**
Track changes in user consent preferences with the `onConsentChanged` event. This allows your app to react dynamically to changes and adjust its data collection and processing accordingly.

- **3. Google Consent Mode Updates**
The `onGoogleConsentModeUpdate` event informs you of changes in Google’s consent status. It is essential to ensure your app stays aligned with Google’s tracking and data collection policies by updating AdMob’s consent preferences when this event occurs.

- **4. Compliance with Privacy Regulations**
By integrating Google Consent Mode with the Axeptio SDK, you ensure that your app complies with privacy regulations like GDPR and CCPA. Both systems will respect the user’s preferences, ensuring data is only processed in accordance with the user’s consent.

By integrating Google AdMob with the Axeptio SDK, you enable your iOS app to manage user consent preferences across both systems seamlessly. This integration helps your app remain compliant with privacy laws while offering a personalized advertising experience. Use the provided event listeners and consent mapping techniques to ensure that user preferences are respected and stored correctly across both Google and Axeptio systems.

<br><br><br>

#### Useful Links:
- [Google AdMob SDK Documentation](https://developers.google.com/admob/ios/quick-start)
- [Firebase Analytics SDK Documentation](https://firebase.google.com/docs/analytics)


For more detailed information, you can visit the [Axeptio documentation](https://support.axeptio.eu/hc/en-gb).
We hope this guide helps you get started with the Axeptio iOS SDK. Good luck with your integration, and thank you for choosing Axeptio!
