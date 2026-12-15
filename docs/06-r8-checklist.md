# R8 checklist: getting obfuscation and optimisation up

Real result from two apps built with this workflow and compared in Play Console:

| App | Obfuscation | DEX optimisation | Notes |
|---|---|---|---|
| App A (small, no Firebase) | **95%** | High | R8: Full mode, Resource shrinking, Repackage classes ticked |
| App B (Firebase + Play Services) | 34% | Medium | Rules copied from Sketchware kept whole libraries |

The big difference was **keep rules**, not the build tool. The Play "Optimisation" and
"Shrinking" percentages can show "-" even when the rating is High, so use the rating
and the obfuscation percentage as your guide.

## 1. Remove blanket keep rules (the most common cause of a low score)
Sketchware's default `proguard-rules.pro` often contains lines like these. **Delete them:**
```
-keep class com.google.firebase.** { *; }
-keep class com.google.android.gms.** { *; }
-keep class com.google.gson.** { *; }
-keep class com.google.gson.stream.** { *; }
-keep class com.android.vending.billing.**
-keep class com.android.billingclient.api.** { *; }
```
Why: these libraries already ship their own consumer rules. A `**` keep makes R8
skip renaming, shrinking and optimising *every class* in them, which can be most of
your DEX. Also delete `-keepclassmembers class * { public void onCreate*(...); ... }`
style rules, which stop renaming in every class.

Keep only what reflection really needs, for example:
```
-keepattributes Signature,*Annotation*,InnerClasses,EnclosingMethod,SourceFile,LineNumberTable
-renamesourcefileattribute SourceFile
-keep class com.google.gson.reflect.TypeToken { *; }
-keep class * extends com.google.gson.reflect.TypeToken
-keep class * extends com.google.firebase.database.GenericTypeIndicator
```
After removing blanket rules, **test every feature** that uses those libraries
(Firebase reads, push notifications, in-app update, JSON parsing, ads, billing).
If something breaks, add a *narrow* keep for just that class from the crash log
(use `mapping.txt` to read the obfuscated trace).

## 2. Enable the optimised resource shrinker
Play Console's R8 panel has a line "Resource shrinking optimised". With AGP 8.12.0
it is opt-in. Add to `gradle.properties`:
```
android.r8.optimizedResourceShrinking=true
```
(`minifyEnabled true` and `shrinkResources true` must be on. From AGP 9.0 this becomes
the default behaviour when the resource shrinker is enabled.)

## 3. Reference configuration (proven in a Play release)
`gradle.properties`
```
android.enableR8.fullMode=true
android.enableJetifier=true
android.useAndroidX=true
org.gradle.jvmargs=-Xmx5g -XX:MaxMetaspaceSize=1g -XX:+HeapDumpOnOutOfMemoryError
android.enableNewResourceShrinker.preciseShrinking=true
android.r8.optimizedResourceShrinking=true
```
`app/build.gradle` (release part)
```groovy
buildTypes {
    release {
        minifyEnabled true
        shrinkResources true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
    }
}
```
`proguard-rules.pro` (base)
```
-keepattributes Signature,*Annotation*,InnerClasses,EnclosingMethod,SourceFile,LineNumberTable
-renamesourcefileattribute SourceFile
-keep public class * extends android.app.Application
-keep public class * extends android.app.Activity
-keep public class * extends android.app.Service
-keep public class * extends android.content.BroadcastReceiver
-keep public class * extends android.content.ContentProvider
-keep public class * extends android.inputmethodservice.InputMethodService
-keep class com.github.megatronking.stringfog.** { *; }
-keepclassmembers class * implements android.os.Parcelable { public static final ** CREATOR; }
-keepclassmembers class * implements java.io.Serializable {
    static final long serialVersionUID;
    private void writeObject(java.io.ObjectOutputStream);
    private void readObject(java.io.ObjectInputStream);
}
-keepclasseswithmembernames class * { native <methods>; }
-dontwarn com.google.android.gms.**
-dontwarn com.google.android.play.core.**
-dontwarn javax.annotation.**
-repackageclasses ''
-allowaccessmodification
-assumenosideeffects class android.util.Log {
    public static *** d(...);
    public static *** v(...);
    public static *** i(...);
}
```
Add a narrow keep only for your own model classes that are serialised by reflection
(for example `-keep class your.package.AppItem { *; }`).

## 4. Other things that lower the score
- Libraries you do not use (remove the dependency).
- Wildcards such as `-keep class your.package.** { *; }` that cover all your own code.
- A debug build instead of `bundleRelease`.
- `-dontobfuscate`, `-dontoptimize` or `-dontshrink` anywhere in the rules.

## 5. About the "Upgrade to AGP 9.0" hint
Play suggests it for the best R8 behaviour. It is optional. AGP 9 needs a newer
Gradle and may break plugins and old properties (for example Jetifier and string
obfuscation plugins). Try it on a **separate branch**, fix the log errors, and compare
the Play numbers before moving your release pipeline.

## 6. Verify
Build, upload the bundle to a closed or internal test track, open the bundle details in
Play Console and read: DEX code optimisation rating, obfuscation %, R8 configuration
ticks, and total DEX size. Keep `mapping.txt` for every release.
