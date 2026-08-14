# HI Android app

A tiny Android app. After you install it and open it, the screen shows **HI**.

## Download it onto your phone

1. Open this repository on GitHub and go to the **Actions** tab.
2. Open the latest **Build HI Android app** run and download the `hi-app` artifact.
3. Unzip the download. You will get `app-debug.apk`.
4. Copy that APK to your Android phone (USB, email, Drive, or similar).
5. On the phone, open the APK. Android will ask you to allow installs from that source — allow it, then install.
6. Open the **HI** app. You should see a white screen with **HI** in the center.

This is a debug APK for personal use. It is not published on the Play Store.

## Build it yourself

You need JDK 17 and the Android SDK.

```bash
cd android-hi-app
./gradlew assembleDebug
```

The APK is written to:

`app/build/outputs/apk/debug/app-debug.apk`
