# Sketchware (.swb) to GitHub Actions: AI-Assisted Guide

Turn a Sketchware Pro backup (`.swb`) into a Gradle Android project that builds
on GitHub Actions, using an AI assistant (e.g. Claude) to do the conversion.
This repository contains **guides only**. It contains no app, no keys and no
project files, and you should keep it that way.

> **Read this first:** [docs/01-WARNINGS.md](docs/01-WARNINGS.md)

## Why this exists
Google Play is introducing a technical-quality rule for DEX code (see
[docs/04-play-25-percent-rule.md](docs/04-play-25-percent-rule.md)). Sketchware's
own build often cannot meet it, because R8 shrinking, optimisation and obfuscation
are limited there. Building with Gradle and R8 in GitHub Actions is one way to get
there.

## The process at a glance
1. **Import your custom Java** into Sketchware Pro's *Java/Kotlin Manager*
   (*Create new* or *Import file*) so that your real code lives in the project.
   The AI treats `data/files/java` as the source of truth.
2. **Back up the project** as `.swb`.
3. **Give the `.swb` and the prompt** from [PROMPT.md](PROMPT.md) to the AI in a
   chat that accepts file uploads.
4. **Download the generated ZIP** and put it in your own **private** repository.
5. **Create a signing keystore** and add GitHub Secrets
   ([docs/03-keystore-and-signing.md](docs/03-keystore-and-signing.md)).
6. **Run the workflow** (Actions, then *Run workflow*) and download the AAB.
7. **Check the DEX numbers** in Play Console before releasing.

## Honest limitations
- The AI-generated project is **not guaranteed to build on the first try**. Logic
  blocks are converted to Java by interpretation, and some blocks may be
  translated imperfectly. Expect to send the build log back and iterate.
- It was tested only by syntax checks and resource cross-checks, not by a real
  device build. **Test the app on a device before publishing.**
- Pasting a repo link into a chat does **not** always let the AI read it.
  Uploading the `.swb` file directly is the reliable method.
- Passing the 25% rule is **not** only about build settings. Your dependencies
  and code size matter too.

## Files
| File | Purpose |
|---|---|
| [PROMPT.md](PROMPT.md) | Copy-paste prompt for the AI |
| [docs/01-WARNINGS.md](docs/01-WARNINGS.md) | Security and privacy warnings |
| [docs/02-step-by-step.md](docs/02-step-by-step.md) | Detailed walkthrough |
| [docs/03-keystore-and-signing.md](docs/03-keystore-and-signing.md) | Keystore, fingerprints, Secrets, Codespaces |
| [docs/04-play-25-percent-rule.md](docs/04-play-25-percent-rule.md) | What the rule says and how to check it |
| [docs/05-troubleshooting.md](docs/05-troubleshooting.md) | Common build errors |

*This is a community guide, not an official Google or Sketchware document.*
