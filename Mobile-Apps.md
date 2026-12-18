# Mobile Apps

VolunTrack ships as native Android and iOS apps built with **Capacitor 8**, which wraps the same React bundle as the website. App ID: `com.voluntrack.voluntrack`. Store submission is tracked in issue #228.

| | Android | iOS |
| --- | --- | --- |
| Project | `android/` (Gradle, needs **JDK 21**) | `ios/App/App.xcodeproj` (Swift Package Manager) |
| Minimum OS | API 24 (Android 7), target/compile 36 | iOS 15 |
| Bundle served from | `https://localhost` | `capacitor://localhost` |

Config is `capacitor.config.json`. Build output in the native folders is gitignored.

## How the app differs from the website

- **API address** — the app builds with `vite build --mode app`, which reads the committed `.env.app` (`VITE_API_URL`, `VITE_SITE_URL`, `VITE_TURNSTILE_SITE_KEY`). The relative `/api` the website uses would point at the phone itself. Never put a secret in `.env.app`.
- **CORS and Turnstile** — both app origins are in the backend's CORS allowlist and in the Turnstile widget's allowed hostnames. Auth is a bearer token in the app's own storage, not a cookie.
- **Welcome screen and app shell** — a native-style first screen and navigation (`src/pages/AppWelcome.jsx`), with icons and splash generated from the existing branding.
- **Reminders** — the app's WebView has no Notification or PushManager, so enabled reminders are booked ahead as **local notifications** (`@capacitor/local-notifications`), computed by the same `computeNextAt()` as the in-app runner. They are re-booked on edit, launch, day change and sign-out, and use inexact alarms.
- **Passkeys and app lock** — see [Sign-in and Security](Sign-in-and-Security).
- **Looks and feels like an app (v0.16.0)** — the app has its own page frame, `src/components/NativeAppLayout.jsx`: a large title that shrinks into a frosted top bar, a back arrow on every page that isn't a tab (and a swipe from the left edge on iPhone), and pull to refresh, which re-opens the page so it loads its data again. `src/lib/nativeUi.js` turns every dimmed dialog into a bottom sheet with a grab handle that a swipe down (or Android's Back) closes, and adds a light haptic to buttons, tabs, switches and the tab bar. Settings is a list of rows, one section per page; Home starts with a goal ring and round shortcuts (`src/components/native/NativeHomeHero.jsx`); Achievements is a grid of badge tiles. Cards are borderless and inset-grouped, fields are filled and 16px (so iPhone doesn't zoom), the font is SF Pro / Roboto, and the floating Help button is hidden on signed-in pages. All of it is scoped under `html.native-app` or `isNativeApp`, so the website is unchanged.
- `isNativeApp` gates app-only behavior.

## Rules for app code

- **Never ask for a permission on page load in the app.** Only on the tap that needs it — e.g. notifications are requested on the Reminders page's Allow button.
- A new device permission needs an `Info.plist` usage string and an `AndroidManifest.xml` entry.
- **Never resolve a promise to a Capacitor plugin object** (e.g. `return (await import(...)).Plugin` from an async function). The plugin proxy throws on the `.then` probe and the app renders blank. Return the module instead.
- The privacy disclosures live in three places that **must agree**: `src/pages/Privacy.jsx`, `ios/App/App/PrivacyInfo.xcprivacy`, and the Data safety / App Privacy answers in `docs/STORE_LISTING.md`. If a change collects something new, update all three. Since v0.5.0 they also disclose the sign-up platform (whether an account was created on the website, Android or iPhone), used only for the admin's sign-up counts; the manifest entry ships with the next iOS build.

## Building

| Command | Does |
| --- | --- |
| `npm run build:app` | `vite build --mode app` then `cap sync` |
| `npm run version:app` | stamps `package.json`'s version into Gradle and Xcode; build number derived from it (0.3.0 → 300) |
| `npm run bundle:android` | version + build + signed release bundle → `android/app/build/outputs/bundle/release/app-release.aab` |

Run in an emulator or simulator by opening the native project in Android Studio or Xcode after `npm run build:app`.

**Trying the current code in a simulator against the local site.** With the local backend and Vite (`--host`) running, `npx cap run ios --live-reload --host <Mac's Wi-Fi IP> --port 5173` (or `android`) opens the app on a simulator or emulator but loads the pages from the local Vite server, so the local test accounts work and edits show at once. `npx cap sync` afterwards puts the normal bundle back.

**Java 21 and the SDK.** The Android build needs JDK 21 and the Android SDK. If the terminal's Java is older, point `JAVA_HOME` at a JDK 21 (Homebrew's `/opt/homebrew/opt/openjdk@21`, or Android Studio's bundled one at `/Applications/Android Studio.app/Contents/jbr/Contents/Home`). If Gradle says *SDK location not found*, set `ANDROID_HOME=~/Library/Android/sdk` (or `sdk.dir` in `android/local.properties`).

**Releases.** v0.16.0 (build 1600) is the latest app version. The apps bundle their own copy of the screens, so screen changes (like v0.12.0's offline banner, Helper Card and new languages) reach app users only with a new store release; server changes reach them at once. Links the app makes for others to open (invite links, school join links, the flyer's QR code) use `VITE_SITE_URL`, never the app's own `localhost` origin.

**Home-screen widget (Android, v0.8.0).** `HoursWidgetProvider` shows counted hours toward the primary goal and a **+ Log hours** button. The web app feeds it through `ProgressWidgetPlugin`, a Capacitor plugin that lives in the app (registered in `MainActivity` before `super.onCreate`), from `src/lib/widget.js`; signing out clears it. The numbers stay in the app's private SharedPreferences. Widget taps open `voluntrack://app/<path>`, routed by `startNativeApp()`. iOS has no widget yet (it needs a WidgetKit extension, an App Group and a paid Apple team).

**Paper-log reader in the apps.** The Tesseract files under `public/tesseract/` ship inside the app. Android's packaging un-gzips `eng.traineddata.gz` and drops the extension, so the Android app loads `eng.traineddata` (`gzip: false` in `src/lib/paperLogOcr.js`); the web and iOS keep the `.gz`.

**Signing.** Android signs with the upload key from the gitignored `android/keystore.properties`, or the `VOLUNTRACK_UPLOAD_*` env vars in CI. Without one, release builds come out unsigned. Enroll in Play App Signing. iOS signs in Xcode with *Automatically manage signing*, then *Product → Archive*. This needs a paid **Apple Developer Program** team: a free Personal Team can't sign the app because of its Associated Domains (passkeys) capability.

Each store rejects a build number it has seen before. To re-upload the same version: `node scripts/mobile-version.mjs 301`.

## Store release

Store screenshots (6 per store, from clean sample data) are in `store-assets/screenshots/iphone/` (1320×2868) and `store-assets/screenshots/play/` (1080×1920). Everything in `docs/STORE_LISTING.md` is prepared: listing copy (with the Play title *VolunTrack: Volunteer Hours* and the latest release notes), graphics, Data safety and App Privacy answers, age rating, App Review notes. What remains is the owner checklist:

- [ ] Google Play developer account ($25 once). A personal account made after Nov 2023 must run a **closed test with 12 testers for 14 days** before production — start early.
- [ ] Apple Developer Program ($99/yr).
- [ ] Reviewer account and demo school on production.
- [ ] Generate the Android upload key, run `npm run bundle:android`.
- [ ] Screenshots; fill in the listings from `docs/STORE_LISTING.md`.
- [ ] Play: internal → closed (12 × 14 days) → production. Apple: Archive → TestFlight → review.

**Risks.** Apple guideline 4.2 can reject apps that are only a web wrapper; native features (local reminders, passkeys, biometric lock) help. Users include minors, so both stores' children and data policies apply.

Passkeys in the apps also need `ANDROID_CERT_SHA256` (including the Play App Signing key's fingerprint) and `APPLE_TEAM_ID` set before the website build — see [Configuration](Configuration).

## Push notifications (v0.11.0)

Phone push uses `@capacitor/push-notifications`. Android goes through Firebase Cloud Messaging (`FIREBASE_SERVICE_ACCOUNT` on the server, `android/app/google-services.json` in the app), iPhone straight to Apple (`APNS_KEY`, `APNS_KEY_ID`, `APPLE_TEAM_ID`, `APNS_TOPIC`; the app has the `aps-environment` entitlement and the two `AppDelegate` forwarding methods). The Android app crashes on `register()` without `google-services.json`, so the app only offers push when built with `VITE_NATIVE_PUSH=1` in `.env.app`. Permission is asked only when the person taps *Turn on* in Settings → Notifications.

