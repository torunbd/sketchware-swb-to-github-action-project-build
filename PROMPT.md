# Prompt for the AI (copy and paste)

*Credit: TorunHero Studio - Mohammad Shuvo Kaium.*

Upload your `.swb` first, then paste everything below the line.

---

You are an experienced Android developer. I uploaded a Sketchware Pro backup (`.swb`).
Build a complete **Gradle Android project** from it that builds on **GitHub Actions**,
and give it to me as a ZIP. Answer in my language.

## 1. Open the .swb
- A `.swb` is a ZIP. Unzip it.
- Files in `data/` (`view`, `logic`, `file`, `library`, `resource`, `view_root`, `project`) are encrypted with
  AES/CBC/PKCS5Padding, key = IV = "sketchwaresecure" (UTF-8, 16 bytes). Some may be plain text, so detect it.
- `project` contains package name, app name, minSdk, targetSdk, version code and name.
- Also use: `data/files/java` (my custom Java), `data/files/resource` (custom res), `data/Injection/androidmanifest`,
  `data/proguard-rules.pro`, `data/custom_blocks`, `data/local_library`, `data/permission`,
  `resources/images|sounds|fonts`, `data/files/app-icon`, `data/files/assets`.

## 2. Generate
1. **Layout XML** from the `view` JSON (honour `convert`, `inject`, `parentAttributes`, root attributes from `view_root`).
2. **Activity Java**: copy classes from `data/files/java` unchanged (they are the real code). For other activities, write Java
   from the `logic` blocks (events, more blocks, custom blocks). Always create `SketchApplication` (static `getContext()`).
3. **Resources**: custom res, images to `drawable-xhdpi`, sounds to `raw`, fonts, launcher icons (mdpi to xxxhdpi, round),
   add `AppTheme` if missing, add `res/raw/keep.xml` for dynamically used resources.
4. **AndroidManifest**: write it yourself from the activity list, launcher, Injection files and permissions.
   No `android:screenOrientation`; add `<uses-feature android:name="android.hardware.screen.portrait" android:required="false"/>`;
   no `BIND_INPUT_METHOD` or `BIND_ACCESSIBILITY_SERVICE` as `uses-permission` (only as service `android:permission`);
   drop classes that do not exist in the sources.
5. **Gradle files** (see section 3) and `.github/workflows/android-release.yml` and `.gitignore`.

## 3. Gradle configuration
- JDK 17, Gradle 8.13, AGP 8.12.0, compileSdk and targetSdk 37, minSdk from the project.
- Root `build.gradle`: buildscript with google(), mavenCentral(), jitpack; classpath AGP, StringFog gradle-plugin 5.2.0 and xor 5.0.0
  (add google-services only if Firebase is really used).
- `gradle.properties`: `android.enableR8.fullMode=true`, `android.enableJetifier=true`, `android.useAndroidX=true`,
  `org.gradle.jvmargs=-Xmx5g -XX:MaxMetaspaceSize=1g -XX:+HeapDumpOnOutOfMemoryError`,
  `android.enableNewResourceShrinker.preciseShrinking=true`.
- `app/build.gradle`: plugins `com.android.application` and `stringfog` (xor, base64, RandomKeyGenerator, fogPackages = my package);
  `minifyEnabled true`, `shrinkResources true`, `proguard-android-optimize.txt`.
- Signing: if `System.getenv('KEYSTORE_FILE')` exists use it with `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`, storeType PKCS12.
- **Dependencies only for what the code really imports** (check imports). Do not add Firebase, billing or ads if unused.
- `gradle.properties` must also contain `android.r8.optimizedResourceShrinking=true`.
- `proguard-rules.pro`: my project rules, but **remove blanket keep rules** such as `-keep class com.google.firebase.** { *; }`, `com.google.android.gms.**`, `com.google.gson.**`, billing, and class-member keeps like `onCreate*` (they block obfuscation); keep only narrow reflection rules (TypeToken, GenericTypeIndicator, my own model classes). Also clean out invalid paths and missing classes. Then add keeps for Application, Activity, Service,
  BroadcastReceiver, InputMethodService, StringFog, Parcelable, Serializable, native, `-dontwarn` rules, `-repackageclasses ''`,
  `-allowaccessmodification`, and Log d/v/i `-assumenosideeffects`.
- Workflow: `workflow_dispatch` only; setup-java 17 temurin; `gradle/actions/setup-gradle@v4` with gradle-version 8.13;
  decode `KEYSTORE_BASE64` to a PKCS12 file and export `KEYSTORE_FILE`; run `gradle assembleRelease bundleRelease --no-daemon --stacktrace`;
  upload the APK, the AAB and `mapping.txt`.

## 4. Replace outdated libraries
Animatoo to `overridePendingTransition(android.R.anim.fade_in, android.R.anim.fade_out)`; Play Core 1.6.3 to `app-update:2.1.0`
(`com.google.android.gms.tasks.*`, `AppUpdateOptions.newBuilder(AppUpdateType.IMMEDIATE).build()`); drop Sketchware's extra wildcard
imports of local libraries; unavailable jitpack libraries get a small local shim class; AdMob smart banner to the adaptive banner size.

## 5. Verify before delivering
Parse all XML; check every `R.*` and `@type/name` has a definition; every Manifest class exists; every `findViewById` type matches the
layout tag (a converted FrameLayout/CardView cast as LinearLayout crashes); imports are complete; run a `javac` syntax check if possible.

## 6. Output
ZIP with `settings.gradle`, `build.gradle`, `gradle.properties`, `app/`, `.github/` at the root. Then give me:
- a short list of assumptions and changes (removed libraries, Manifest changes, broken blocks you repaired),
- an honest list of limitations (for example, no real Android SDK build was possible),
- anything suspicious in my code (old package names inside strings, empty block parameters).

I will send build logs if something fails. Remind me that my app repository must be **private** and that I must increase `versionCode` for every release.
