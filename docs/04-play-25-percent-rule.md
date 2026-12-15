# The Google Play "25% DEX optimisation" rule

## What it says
According to Google's published Play policy announcement, apps with **more than 10 MB
of DEX code** (games: more than 50 MB) must reach at least **25% for each of three
metrics**: *optimisation*, *shrinking* and *obfuscation*, using R8 or a comparable tool.
Google's policy page lists **27 January 2027** for this change, and some coverage
mentions February 2027. Check the current wording and dates on the official
[Play policy timeline](https://developer.android.com/distribute/play-policies)
before you rely on them, as they can change.

Important details:
- The requirement applies when your **total uncompressed DEX is above 10 MB**.
  Smaller apps are below the threshold, but staying well optimised is still good.
- It is checked **per metric**: 25% obfuscation alone is not enough.
- A separate rule (Zero-Tap Sign-In via the Restore Credentials API, from April 2027)
  applies to apps that have user logins. It is unrelated to DEX.

## Where to look in Play Console
Open your uploaded bundle (App bundle explorer / the bundle's details page) and find
the **DEX code optimisation** section. It shows: *Optimisation percentage*,
*Obfuscation percentage*, *Shrinking percentage*, *R8 configuration* and
*Total uncompressed DEX size*.

Example from a real before/after of the same app:

| | Before | After |
|---|---|---|
| DEX code optimisation | Low | Medium |
| Obfuscation | 2% | 34% |
| Total uncompressed DEX | 20.3 MB | 5.97 MB |

## How this project setup helps
- `minifyEnabled true` and `shrinkResources true` turn R8 on for release.
- `proguard-android-optimize.txt` enables optimisation (not the plain
  `proguard-android.txt`).
- `-repackageclasses ''` and `-allowaccessmodification` increase obfuscation.
- `android.enableR8.fullMode=true` enables stricter, more aggressive R8.
- Fewer unused libraries means less DEX. Only add dependencies the code really uses.

## If a metric stays low
- Look for broad `-keep class ** { *; }` rules. They block optimisation and
  obfuscation. Narrow them down.
- Remove unused libraries and old wildcard keeps.
- Check that you built the **release** bundle (`bundleRelease`), not debug.
- Percentages can show "-" until Play finishes processing.
- Play Console may suggest a newer AGP for the "R8 configuration" line. Upgrade
  only after checking that your plugins (for example string-obfuscation plugins) support it.

## Reality check
Reaching the thresholds depends on your code and libraries. This guide cannot
guarantee a pass, so **verify the numbers in Play Console** for each release.
