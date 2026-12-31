# Lowkey Drum Machine

A browser-based step sequencer drum machine, also packaged as an offline-capable Android app with Capacitor.

## Run and build the web app

Requires Node.js 24 or newer.

```sh
npm ci
npm run build
```

The static site is generated in `dist/`. To preview it locally, run `npx vite --host 127.0.0.1`.

## Build the Android project

Install Android Studio and its Android SDK, plus JDK 21. Then run:

```sh
npm ci
npm run android:add
npm run android:sync
npm run android:open
```

`android:add` creates the native Android project once. After web app changes, run `npm run android:sync` to refresh its bundled assets. In Android Studio, create a signed Android App Bundle using **Build → Generate Signed Bundle / APK → Android App Bundle**.

The `Build Android app` GitHub Actions workflow also builds an **unsigned** `.aab` and uploads it as a 14-day artifact. Download that artifact from a successful workflow run, then sign the bundle before uploading it to Google Play. No signing keys are stored in this repository.

## Publish on Google Play

Publishing requires a Google Play Console developer account and a signed App Bundle. Create the app in Play Console, configure the store listing and policy declarations, upload the signed `.aab` to an internal test track, and complete Google Play's review and testing requirements before production release.

The app's privacy policy is published at `https://djunstoppable.github.io/lowkey-drum-machine/privacy.html`.
