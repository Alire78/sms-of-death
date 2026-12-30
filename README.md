# WAP Push Lab — Safe Data SMS Test

Features:
- Local Hex payload editor and byte-level analyzer.
- Destination number field.
- Optional Data SMS test sends only the fixed ASCII marker `WAPLAB-SAFE-TEST` to destination port `49999`.
- The editable payload is never transmitted.
- No code path sends to WAP Push port 2948 or invokes Android's WAP Push parser.

Build:
1. Open this folder in Android Studio with JDK 17.
2. Install Android SDK Platform 35 and allow Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`.

Note: The Android API reports submission to the telephony stack, not guaranteed delivery. Both carrier and receiving device must support the relevant data-SMS behavior. This project source is provided; an APK binary is not included.
