# Troubleshooting

| Problem | Fix |
|---|---|
| `git push` rejected (fetch first) | `git pull --rebase origin main`, then `git push` |
| `Keystore was tampered with` / wrong password | Wrong password or alias; re-run `keytool -list` locally |
| Keystore is BKS | Convert to PKCS12 ([03](03-keystore-and-signing.md)) |
| R8 `OutOfMemoryError` | Raise `org.jvmargs` in `gradle.properties` (for example `-Xmx5g`) |
| Manifest merger: `@style/AppTheme` or `@string/...` not found | Add the missing style or string to `styles.xml` / `strings.xml` |
| `Duplicate resources` | A drawable XML and a PNG share a name; rename one |
| `Version code already used` | Increase `versionCode` in `app/build.gradle` |
| Firebase auth or database errors | Check `minSdk` (23 or higher), `google-services.json` package name |
| App crashes on launch right after install | Make sure an `Application` class exists and is set in the Manifest |
| `ClassCastException` on a dialog | A view declared as `LinearLayout` is a `CardView` or `FrameLayout` in the XML; fix the declared type |
| Missing library class | Add only the dependency that the code imports; avoid adding everything |
| Accessibility / package checks fail at runtime | Search the code for old package names such as `com.old.app/...` |

When you send a build log to the AI, send the **first error and the lines around it**,
not only the last lines. Remove secrets and passwords from logs before sharing.
