# Mobile apps (iOS, Android, React Native)

> Use PostHog's open-source mobile SDK and point it at Sequential with your PostHog ingest key and API URL. Events and session replay both arrive.

> **In short**
>
> - Sequential has no mobile SDK of its own. It serves the protocol PostHog’s mobile SDKs speak.
> - Use the project’s PostHog ingest key (`sq_posthog_…`), not the Sequential browser key (`sq_sequential_…`).
> - On iOS and Android, masking happens on the device. The project’s masking settings in Sequential do not apply to mobile.
> - After you install, open one replay. On iOS it can be all black: see step 4 in [Check it works](#check-it-works).

## Choose the SDK for your platform

Before you start:

1. Get the project’s PostHog ingest key. It starts with `sq_posthog_`. It is the same key that posthog-js uses on a website. To find it, see [Where the values come from](/docs/install#where-the-values-come-from). Do not use the Sequential browser key (`sq_sequential_…`): Sequential refuses that key from a mobile app.
2. Recording is switched on per platform in **Settings › Recording & data › Record on**.

Then choose the SDK for your platform:

| Platform | SDK | Status |
|---|---|---|
| [iOS (Swift)](#ios-swift) | `posthog-ios` | Replay tested with a real app on the iOS simulator |
| [Android (Kotlin)](#android-kotlin) | `com.posthog:posthog-android` | Replay tested with a real Jetpack Compose app on the Android emulator |
| [React Native](#react-native) | `posthog-react-native` | Accepted but not yet verified |
| Flutter | `posthog_flutter` | Accepted but not yet verified. This page has no Flutter snippet. |

Recommended minimum versions: `posthog-ios` 3.73.0, `com.posthog:posthog-android` 3.64.0, `posthog-react-native` 5.4.0 and `posthog_flutter` 5.41.0. When Sequential is briefly busy, it asks the SDK to wait and send again. Older versions can drop events then. These versions keep them in the SDK's queue, up to its size limit, and send them later. If you record replays on iOS, use `posthog-ios` 3.98.0 or later, because earlier versions mask less: see [Masking on iOS](#masking-on-ios).

> **If people can refuse tracking in your app, keep their choice**
>
> The iOS and Android SDKs, and version 5 of the React Native SDK, keep a refusal (`optOut()`) separately for each key. Flutter uses the iOS and Android SDKs. If you change the key in an app that already uses PostHog, the SDK does not find an old refusal, and it sends data about a person who refused.
>
> You need to do nothing if your app sets the SDK up only after the person has agreed. If not, tell the SDK before it starts: set `config.optOut = true` before setup on iOS and Android, or `defaultOptIn: false` in the `options` in React Native. For Flutter, see the last point.
>
> - If your app keeps the choice in its own storage, do this for each person who refused.
> - If only the SDK knows the choice, do this for everybody, ask again, and call `optIn()` when the person agrees.
> - In Flutter, set `config.optOut = true` before `Posthog().setup(config)`. This works only if your Dart code starts the SDK. If the native files of the app hold the PostHog token, the SDK starts before your Dart code runs. So set `com.posthog.posthog.AUTO_INIT` to `false` in `AndroidManifest.xml` and in `Info.plist`. When the person agrees, call `Posthog().optIn()`; before version 5.51.0 its name is `Posthog().enable()`. Use 5.51.1 or later if the app records replays: from that version, a refusal also stops a replay that is running.

### When do changes to Record on and to the key take effect?

Recording is switched on per platform in Sequential (Settings › Recording & data › Record on: Web, iOS, Android), with Share of sessions recorded and Shortest session kept. From 23 December 2026, a React Native or Flutter app is recorded only while both iOS and Android are on. The SDK caches that config and picks up a change on its next launch with network. Until then, an open app can go on capturing, but Sequential refuses the recordings of a platform that is off. Revoking the PostHog ingest key stops events and replay on the next launch.

### For coding agents

If the person has no Sequential key yet, create a trial for them. Do not leave a placeholder key in the code. The key starts with `sq_posthog_`. If the key that you have starts in a different way, for example `sq_sequential_` (the key of the Sequential browser SDK), stop and ask the person for the project’s PostHog key. Do not put that key in the app: Sequential refuses it with 401 `unknown_ingest_key`, and the SDK then drops the events, often with no error. Send one call: `POST https://api.usesequential.com/api/agent/provision` with the JSON body `{"owner_email": "<the person's email>", "platform": "ios"}` (or `android`, `react-native`). Ask the person for their email if you do not have it. The answer has the key and the snippet. Until the person claims the trial, it records no replays and keeps up to 100 sessions. Sequential sends the person an email with a claim link. Tell the person to claim the trial within 72 hours. If nobody claims it, Sequential erases it. See [Let your agent set up a trial](/docs/agent-trial).

The setup code on this page leaves out the DevTools settings of [Enable DevTools on mobile (optional)](#enable-devtools-on-mobile-optional) on purpose. Add them only if the user asks for them.

## iOS (Swift)

1. Add version 3 of the `posthog-ios` package, 3.98.0 or later. In Swift Package Manager, add `https://github.com/PostHog/posthog-ios` with the rule Up to Next Major Version from 3.98.0. In CocoaPods, use `pod 'PostHog', '~> 3.98'`.
2. Set it up once at launch with this code. If the app already uses PostHog, change the key and `host` in its existing setup call and add the replay options. Do not add a second setup call.

```swift
import PostHog

let config = PostHogConfig(projectToken: "YOUR_POSTHOG_INGEST_KEY", host: "https://api.usesequential.com")
config.sessionReplay = true
config.sessionReplayConfig.screenshotMode = true // version 3 only: required for SwiftUI screens
PostHogSDK.shared.setup(config)
```

`projectToken` is the project’s PostHog ingest key, which starts with `sq_posthog_`, not the Sequential browser key (`sq_sequential_…`). An older setup call can have the name `apiKey` in its place.

Sequential tested version 3 with a real app. If your app already uses version 4, leave out the `screenshotMode` line: version 4 does not have it and always records screenshots. Sequential accepts the events and the replay of version 4, but has not yet tested it with a real app.

3. In a SwiftUI app, name each screen, as in [Name your SwiftUI screens](#name-your-swiftui-screens).
4. Check the install, as in [Check it works](#check-it-works).

### Name your SwiftUI screens

Automatic screen capture reports the same hosting-controller class for every SwiftUI screen, so add `.postHogScreenView("Checkout")` to each screen, or call `PostHogSDK.shared.screen("Checkout")`. If the app does not name a screen, SwiftUI gives it a framework container name. Such a name is not a page.

### Masking on iOS

Masking happens on the device. With the setup code (screenshot mode), posthog-ios masks text, text fields, buttons with a title and most images by default, in SwiftUI views and in UIKit views. Use version 3.98.0 or later for this. The minimum of 3.73.0 above is about sending events, not about masking. Earlier versions can leave these visible:

- before 3.92.4: animated or highlighted images in a `UIImageView`
- before 3.92.5: text and images in a SwiftUI `Canvas`, in a `.drawingGroup()` and in Swift Charts
- before 3.92.6: the corners of a masked area
- before 3.93.1: images inside a text, and parts of a button title or an image that are drawn outside their view
- before 3.98.0: screens made with Compose Multiplatform

Version 3.98.2 does not mask SF Symbols and images from the asset catalog in a UIKit `UIImageView` or inside a text. It also does not look for text or pictures that your own code draws in a UIKit view. Hide such a view with `.postHogMask()` in SwiftUI, or with `ph-no-capture` as its `accessibilityIdentifier` in UIKit.

Before you rely on the masking, make a replay of your own app with test data and look at every screen in it.

Opt a view out with `.postHogNoMask()` only where that is safe. Mask custom secure views (a PIN pad, for example) yourself. The project’s masking settings in Sequential do not apply to mobile.

In posthog-ios 3.93.6 (tested 6 November 2026), the default image masking made every frame of the replay black in a test app with an image that fills the screen as a background. See [If the iOS replay is all black](#if-the-ios-replay-is-all-black). If a replay is all black, add `config.sessionReplayConfig.maskAllImages = false` to the setup, but only if the images in your app show no personal data.

### Text fields and taps on iOS

As of posthog-ios 3.92.0, `config.captureElementInteractions` is off by default, and the setup code does not turn it on. If your app turns it on, the SDK sends an `$autocapture` event each time a person stops editing a `UITextField` or a `UITextView`. A SwiftUI `TextField` uses a `UITextField`, so this applies to it too.

The event carries the text of the field, up to 255 characters. The SDK does not remove card numbers, emails or names from it. From 18 October 2026, Sequential stores an email in its usual form, a card number, a JWT or a Bearer or Basic credential in this text as `[redacted]`. The people in your project can see the stored text in the dashboard, but agent tools never get it.

To keep a field out, do one of these:

- Use secure entry: `isSecureTextEntry = true`, or a SwiftUI `SecureField`.
- Set a sensitive `textContentType` on the field, for example `.creditCardNumber`, `.emailAddress`, `.telephoneNumber`, `.password`, `.oneTimeCode`, `.familyName`, `.fullStreetAddress` or `.postalCode`. The SDK has a list of 23 such types. `.givenName` (the first name) is not on the list.
- Put `ph-no-capture` in the `accessibilityIdentifier` or the `accessibilityLabel` of a UIKit view. The SDK then sends no event from that view or from a view in it. On a SwiftUI text field, put it in the identifier, for example `.accessibilityIdentifier("ph-no-capture-card")`.
- To send no element text from the whole app, set `config.captureAutocaptureElementText = false` (from posthog-ios 3.81.0). The SDK still sends taps, with the `postHogLabel` ids of your views. Your own events and session replay do not change.

Taps send some text too. With `captureElementInteractions` on, a tap on a UIKit button sends its title. A tap on a label sends no text.

With `config.captureSwiftUIElementInteractions` on (from posthog-ios 3.81.0, off by default), a tap on a SwiftUI view sends its `postHogLabel` or its accessibility identifier, not its visible text. Do not put personal data in button titles or in accessibility identifiers.

### If your app turns on captureElementInteractions

The SDK sends the event when the field loses focus. An empty field sends no text, and not its placeholder.

If the SDK cut the text of the field, 9 or more digits or the start of an email just before the cut become `[redacted]` too. On 18 October 2026, Sequential tested this with a real SwiftUI app on the iOS simulator: it stored a typed card number and an email as `[redacted]`. Names, phone numbers, addresses and other text stay as typed, and events stored before that date keep the text.

## Android (Kotlin)

1. Add version 3 of the `com.posthog:posthog-android` dependency, 3.64.0 or later: `implementation("com.posthog:posthog-android:3.77.1")`.
2. Set it up in `Application.onCreate()` with this code. If the app already uses PostHog, change the key and `host` in its existing setup call and add the replay options. Do not add a second setup call.

```kotlin
import com.posthog.android.PostHogAndroid
import com.posthog.android.PostHogAndroidConfig

val config = PostHogAndroidConfig("YOUR_POSTHOG_INGEST_KEY", host = "https://api.usesequential.com")
config.sessionReplay = true
config.sessionReplayConfig.screenshot = true // version 3 only: required for Jetpack Compose screens
PostHogAndroid.setup(this, config) // in Application.onCreate()
```

The first value is the project’s PostHog ingest key, which starts with `sq_posthog_`, not the Sequential browser key (`sq_sequential_…`). Write it without a name, as in the code: its name is not the same in all versions. If the key is wrong, the SDK drops the events, often with no error.

Sequential tested version 3 with a real app. If your app already uses version 4, leave out the `screenshot` line: version 4 does not have it and always records screenshots. Sequential accepts the events and the replay of version 4, but has not yet tested it with a real app.

3. In a Jetpack Compose app with one Activity, name each screen, as in [Name your Jetpack Compose screens](#name-your-jetpack-compose-screens).
4. Check the install, as in [Check it works](#check-it-works).

### Name your Jetpack Compose screens

posthog-android names a screen by its `Activity` class, for example `DashboardActivity`. Sequential uses this name as the page: see [Screens are pages](#screens-are-pages). The SDK does not see Jetpack Compose navigation inside one `Activity`. So an app with one `Activity` and a `NavHost` shows all its screens as one page. To name each screen, call `PostHog.screen()` with the route when the destination changes:

```kotlin
import com.posthog.PostHog

navController.addOnDestinationChangedListener { _, destination, _ ->
    destination.route?.let { PostHog.screen(it) }
}
```

### Masking on Android

Masking happens on the device. As of posthog-android 3.72.3, `maskAllTextInputs` is on by default. In screenshot mode, this setting masks every Jetpack Compose `Text`, not only the text fields. The replay then shows black bars in place of the text.

Opt a composable out with `Modifier.postHogUnmask()` only where that is safe. The project’s masking settings in Sequential do not apply to mobile.

Do not turn off `maskAllTextInputs` in an app with text fields that can hold personal data. In a test on 7 November 2026 with posthog-android 3.72.8 in screenshot mode and `maskAllTextInputs = false`, the replay showed the text typed into every text field except password fields, for example an email address. posthog-ios masks fields with a sensitive content type, but posthog-android has no such rule. The text was in no stored event, only in the pixels of the replay screenshots.

> **Android: a background image is not masked in wireframe mode**
>
> As of posthog-android 3.72.3, in wireframe mode (the default), the SDK sends an image that is set as the background of a view, and Sequential shows it in the replay. This is so also with `maskAllImages` on, and also on a view with `ph-no-capture` in its tag or its content description. Do not use a background image that can show personal data.

### Android: a still screen adds no frames

posthog-android records a replay frame only when the screen draws again. A screen that does not change adds no frames, also while the app is in the foreground. So a replay can end before the last event of the session: it ends at the last change on the screen. In a test on 7 November 2026 with posthog-android 3.72.8, the replay ended at the last screen change, 15 seconds before the session’s last event. The SDK sent no frames for that time, so Sequential stored none.

### How ph-no-capture and ph-no-mask work on Android

- In wireframe mode, `ph-no-capture` masks only the text of a `TextView` (also a button or a text field), the items of a `Spinner`, and the image of an `ImageView`. It does not mask an `ImageView` that shows a colour, vector, gradient, layer or inset drawable. It does not apply to the views inside the marked view.
- `ph-no-mask` takes precedence over `ph-no-capture`, and it also applies to the views inside.
- In screenshot mode, a view with `ph-no-capture` is masked as a whole, with its background.

## React Native

React Native (and Flutter, via `posthog_flutter`) are accepted but not yet verified against Sequential.

Sequential records a React Native or Flutter app only while both iOS and Android are on, in Settings › Recording & data › Record on.

> **A React Native replay can show the text on the screen**
>
> In a React Native app on Android, a replay can show the text on the screen, for example a name in a heading or a list. This is so also with the default masking. The SDK describes `maskAllTextInputs` as masking all text, but in our test only text typed into fields was masked, and images by their own setting, `maskAllImages`. Headings, labels and lists stayed readable. The project’s masking settings in Sequential do not change this, Strict included.
>
> If the screens of your app show personal data, do not turn session replay on: leave `enableSessionReplay: true` out of the setup code, and do not call `startSessionRecording()`. Your events still arrive. If you need the replays, hide each part that shows personal data, as in [Hide text in React Native](#hide-text-in-react-native).
>
> If replay is already on, turn it off in the app and publish a new version. To stop the replays without a new version, turn off iOS and Android under Settings › Recording & data › Record on: Sequential then refuses the replays of all your mobile apps. Replays that are already stored keep the text until their [replay period](/docs/retention-and-deletion#the-replay-period) ends. You cannot delete a single replay.
>
> Tested on 23 December 2026 on the Android emulator, with React Native 0.89.1 and `posthog-react-native` 5.0.0 and 5.6.0. Sequential has not tested other versions, or the masking of React Native on iOS.

1. Add version 5 of `posthog-react-native`, 5.4.0 or later, and version 3 of `@posthog/react-native-plugin`. Without the plugin, the app records no replay. The plugin needs React Native 0.75 or later. On iOS, it also needs iOS 15 or later and Xcode 26 or later (26.3 or later with CocoaPods).

```sh
npm install posthog-react-native@^5.4.0 @posthog/react-native-plugin@^3
```

2. Build the native app again, because the plugin has native code. In an Expo app, run `npx expo prebuild --clean` first. In other apps, run `pod install` in the `ios` folder first.
3. Wrap the app with this code. If the app already uses PostHog, change the key and `host` in its existing setup call and add the replay options. Do not add a second setup call.

```tsx
import { PostHogProvider } from 'posthog-react-native';

<PostHogProvider
  projectToken="YOUR_POSTHOG_INGEST_KEY"
  options={{
    host: "https://api.usesequential.com",
    // Leave the next line out if your
    // screens show personal data.
    enableSessionReplay: true,
  }}
>
  {/* your app */}
</PostHogProvider>
```

`projectToken` is the project’s PostHog ingest key, which starts with `sq_posthog_`, not the Sequential browser key (`sq_sequential_…`). In version 4 of `posthog-react-native`, its name is `apiKey`. Version 5 ignores `apiKey`, and the app then sends nothing.

4. After you install, check Sources on Settings › Setup, as in [Check it works](#check-it-works).

### Hide text in React Native

`PostHogMaskView` hides what is inside it. The replay shows a black box in its place. Wrap each part of a screen that can show personal data:

```tsx
import { Text } from 'react-native';
import { PostHogMaskView } from 'posthog-react-native';

<PostHogMaskView>
  <Text>{customer.name}</Text>
</PostHogMaskView>
```

It hides only what you wrap. Text outside it can still show in a replay, also on a screen that you add later. Before you publish the app, make a replay with test data and look at every screen in it.

Do not put an `aria-label` on `PostHogMaskView`: it replaces the mark that hides the view, and the text can then show in the replay. Put the `aria-label` on the view inside.

Tested on 23 December 2026 with one line of text, on the Android emulator with `posthog-react-native` 5.6.0. Sequential has not tested it with other versions or on iOS.

## Check it works

1. Build and run the app on a device or simulator and move through a few screens. Recording starts only when the app is active with no system alert on top.
2. In Sequential, open **Settings › Setup**. Under Sources, PostHog shows as "receiving" within about a minute of the first event.
3. Open **Analyse › Sessions**. The first recording shows there after the app was in the foreground for the Shortest session kept time (Settings › Recording & data). It can show up to about 6 minutes later.
4. On iOS, open one replay. If it is all black, add `config.sessionReplayConfig.maskAllImages = false` to the setup, but only if the images in your app show no personal data.

If nothing arrives, check these:

- The key is the PostHog ingest key. Sequential refuses a wrong key with 401 `unknown_ingest_key`, and the SDK then drops the events. To see this in the log, follow [In a phone app](/docs/verify#in-a-phone-app).
- `host` (the API URL) has no trailing path.

[Check that your install works](/docs/verify) shows what each failure looks like.

### If the iOS replay is all black

In posthog-ios 3.93.6 (tested 6 November 2026), `config.sessionReplayConfig.maskAllImages` is `true` by default. The SDK then masks images, also one that fills the screen as a background. The exceptions are in [Masking on iOS](#masking-on-ios). In a test app with such a background, every frame of the replay was black. With `maskAllImages` set to `false`, every frame showed the screen, and the text stayed masked.

Email and password fields stay masked with both values: the SDK masks a secure entry field and a field with a sensitive `textContentType`.

## What is supported

Only PostHog’s mobile SDKs are supported on mobile. Mixpanel and Amplitude native SDKs are not supported, and neither are Smartlook’s. Server-side SDKs of other tools are rejected. To send events from your own server, use Sequential’s [backend SDK for Node](/docs/backend-sdk).

What Sequential does with PostHog (mobile) traffic:

| Capability | Support | Notes |
|---|---|---|
| Custom events | Yes | Same wire protocol as web (`/batch`, gzipped). |
| Page / screen views | Yes | `$screen` events. |
| Autocaptured clicks & forms | Partial | Sequential sorts the `$autocapture` events that the SDK's own autocapture sends into event classes. Mobile autocapture varies by platform. |
| Identify (user id) | Yes | Top-level `distinct_id`. |
| User properties | Partial | As on web: `$set` / `$set_once` are kept on the event but not stored as user properties. |
| Groups / accounts | No | As on web: Sequential accepts group calls, but `$groups` stays an event property: no accounts. |
| Errors | Partial | Manually captured `$exception` events only. |
| Session replay | Yes | Sequential stores PostHog's mobile session replay (iOS, Android) as sent and plays it. iOS replay is tested with a real app on the iOS simulator. Android replay is tested with a real Jetpack Compose app on the Android emulator (posthog-android 3.72.3). Masking is set in the SDK on the device. React Native and Flutter are accepted but unverified. |
| DevTools: errors, console, network, performance | Partial | No JavaScript errors or page performance. Console logs only when the project records message text and the app sets iOS `captureLogs` (Android logcat is on by default). Network timing: iOS URLSession by default, Android needs `PostHogOkHttpInterceptor`. Flutter: no console logs, and network timing is not yet tested. See [Mobile apps](/docs/mobile). |
| Feature flags, surveys, experiments | No | As on web: Sequential’s remote config turns flags, surveys and heatmaps off; `/flags` and `/decide` have no route. Flags evaluate as off. |
| Server-side SDKs | No | Browser and PostHog mobile SDKs only. Sequential rejects server-side SDK user agents as bots (403). To send events from your own server, use Sequential’s backend SDK for Node. |

### Which tests did Sequential run with real apps?

- On 18 October 2026, Sequential tested the iOS masking in screenshot mode with a real app on the iOS simulator. The replay masked every text, text field and button of that app, in SwiftUI views and in UIKit views.
- On 18 October 2026, Sequential stored and played the replay of a Jetpack Compose app with posthog-android 3.72.3 on the Android emulator.
- iOS replay is tested with a real app on the iOS simulator.
- On 18 October 2026, Sequential tested the iOS text-field redaction with a real SwiftUI app on the iOS simulator: it stored a typed card number and an email as `[redacted]`.
- On 6 November 2026, Sequential tested posthog-ios 3.93.6 with a test app: see [If the iOS replay is all black](#if-the-ios-replay-is-all-black).

### What happens while the phone has no connection?

PostHog’s mobile SDKs keep events and recordings on the phone and send them later. Both stay when the app closes. On Android, they are in the app’s cache, so clearing the cache deletes them.

- Events: up to 1,000 by default. Above that, the oldest go first. Sequential shows each event at the time when it happened, not when it arrived.
- Recordings: up to 1,000 recorded parts, apart from the events. Above that, the oldest go first. So after a long time without a connection, the beginning of the recording can be missing.
- On Android, the connection alone does not send the waiting parts of a recording. They go out when the app records new screens or goes to the background.
- The first start after the install needs a connection to record. An app in React Native that starts without a connection may not record until its next start with one. Events do not need this.

## Screens are pages

From 6 November 2026, Sequential uses the screen name of a mobile app as the page of each event that has no URL. PostHog’s mobile SDKs send no URL. They send the name of the last screen (`$screen_name`) with each event. The page is `/` and the name, for example `/Checkout`.

You see it in People, in Sessions, in the page count of the player, in the page filters, in funnels and in `get_overview`. The screen page is for display only. Sequential does not use it to group cases.

From 8 November 2026, the session page of a session from a mobile app says screen and tap in place of page and click. For example, it says "moved through 6 screens", "Tapped", "Unnamed screen" for a screen with no name, and "No screen view, tap or custom event was recorded in this session." Sequential knows that a session is from an app when its events come from PostHog’s iOS, Android, React Native or Flutter SDK, or when its recording is a mobile recording. A WebView in an app sends web events, so its session uses web words.

From 8 November 2026, Analyse › Sessions and People also use the words of the project. Sequential reads which platforms sent the project events in the last 30 days that Sequential keeps. With only an app, the column heads say "Screens" and "Entry screen", and People speaks of one-event visitors. With a website and an app, the heads say "Pages and screens" and "Entry page or screen". With only a website, nothing changes.

### How Sequential turns a screen name into a page

- Sequential tidies the name. It removes the spaces at the start and the end, and quotes around the name. It removes generic arguments (`CheckoutView<AnyView>` becomes `CheckoutView`) and a module prefix (`MyApp.CheckoutView` becomes `CheckoutView`). An id in the name, such as a UUID or a number of 4 or more digits, becomes `:id`.
- The name of a framework container, such as `NavigationStackHostingController<AnyView>`, `TabHostingController` or `EXHost`, is not a page. A name that starts with `_`, such as `_UISceneHosting`, is not a page either. SwiftUI and UIKit give every screen such a name if the app does not name it. So name your SwiftUI screens: see [Name your SwiftUI screens](#name-your-swiftui-screens).
- A name with `@` (it can be an email) is not a page. A name of more than 60 characters after the tidy is not a page.
- From 7 November 2026, on Android, a launcher `<activity-alias>` is not a page. Some apps start through an alias in the manifest, for example `MainActivityAlias1`, that opens the first real screen at once. Sequential keeps the screen view of the alias, but it does not count it as a page. So the first real screen is the entry page of the session. This applies only when all of these are true: the screen name ends in `Alias`, with or without a number; the app opened 1 second or less before or after the screen view; and no tap or other action came before the next screen. Sequential checks this in each upload from the app, so an alias stays a page if the next screen comes in a later upload. Other screens that show for a short time, such as a splash screen, stay pages. Screen views stored before this change stay as they were.

## Enable DevTools on mobile (optional)

The replay’s DevTools drawer can show a mobile app’s console logs and network timing. Both need a setting in the app that the setup code on this page deliberately leaves out. Add them only if the user asks for them. JavaScript errors and page performance are web only. Flutter sends no console logs. From `posthog_flutter` 6.5.0, a Flutter app can add its network requests to the replay, with a network adapter or with `Posthog().captureNetworkRequest()`. Sequential has not yet tested this.

### Console logs

Sequential asks the app for logs only when the project turns on Console message text (Settings › Recording & data › What a recording carries). On iOS the app must also opt in:

```swift
config.sessionReplayConfig.captureLogs = true // optional: console logs for DevTools
```

Android sends logcat by default. The mobile SDK always sends message text; Sequential keeps it only because that setting is on. React Native: `captureLog` (on by default) maps to iOS `captureLogs`.

### Network timing

A network row has the timing, status and size of one request, following the project’s Network requests switch. iOS records URLSession requests by default. Android needs PostHog’s interceptor on the OkHttp client:

```kotlin
import com.posthog.PostHogOkHttpInterceptor
import okhttp3.OkHttpClient

// optional: network timing for DevTools, on the OkHttp client your app already builds
val client = OkHttpClient.Builder()
  .addInterceptor(PostHogOkHttpInterceptor())
  .build()
```

Mobile network rows are metrics only: method, URL, status, duration and size. From 18 November 2026, the URL keeps its query values, unless the project turns on Remove query values: then they are redacted unless listed under Query values kept. PostHog’s SDKs never send headers or bodies. React Native: network telemetry is iOS only.

### Why does the replay not show the SDK’s own calls to Sequential?

From 6 November 2026, a replay leaves out the requests to the host that the SDK sent the replay to. So the SDK’s own calls to Sequential are not shown, and they are never a failed request of your app. A request to another Sequential host, for example a call from your app to the Sequential API, stays. Sequential also answers the SDK’s feature flag calls (`/flags` and `/decide`) with no flags, so these calls do not fail. Recordings stored before then do not change.

## Next steps

- [Check that your install works](/docs/verify): what each failure looks like, for every SDK that Sequential accepts.
- [Session replay masking and redaction](/docs/masking-and-redaction): what masking and redaction do, and what neither one catches.
- [Session replay recording settings](/docs/recording-settings): each control on Settings › Recording & data.
- [DevTools in session replays](/docs/devtools): the console, network requests, errors and page performance behind a session replay.
