# Warnings: please read before you start

## 1. Keep your generated project in a PRIVATE repository
This guide repository may be public. **Your app repository must be private.**
The generated project contains:
- your full source code and business logic,
- `google-services.json` (Firebase API key, database URL, project ID),
- URLs, tokens or other strings that were inside your logic blocks,
- your CI workflow and references to your Secrets.

Never fork this guide repository and commit your app into the fork if the fork is public.

## 2. A `.swb` file is NOT a secret container
The `.swb` "encryption" uses a key that is publicly known (it is the same for
every Sketchware project). Anyone who gets your `.swb` can read your whole project.
**Never upload a `.swb` to a public place.** Upload it only to the AI chat you
trust, and delete it afterwards if the service allows.

## 3. Keystore and passwords
- Never commit `.jks`, `.keystore`, `.p12` or password files. Your `.gitignore`
  must contain `*.jks`, `*.keystore`, `*.p12`.
- Never paste a keystore password, or the Base64 text of a keystore, into an AI
  chat, an issue, a screenshot or a public log.
- If a keystore or password is ever exposed, treat it as compromised. If you use
  Play App Signing, request an **upload key reset** in Play Console. If you do not
  use it, you cannot replace the key of a published app, so protect it from the start.
- **Back up your keystore** (offline drive plus a second location). A lost app-signing
  key can mean you can never update the app.

## 4. GitHub Secrets
- Use *repository secrets* (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`,
  `KEY_PASSWORD`). Never write them into workflow files.
- Keep the repo private. On public repos, workflows triggered from forks and
  careless `echo` commands can leak secrets into logs.
- The workflow should run only on `workflow_dispatch` (manual), not on every push.

## 5. AI output must be reviewed
- Treat generated code as a draft. Read the Manifest permissions and the list of
  assumptions that the AI gives you.
- Check strings that refer to package names. Apps cloned from older projects
  often keep an old package name inside logic (for example accessibility-service
  checks or Play Store links), which breaks features silently.
- Do not release to production straight away: use internal or closed testing first.

## 6. Play policy still applies
Sensitive permissions (Accessibility service, Device Admin, Usage access,
`QUERY_ALL_PACKAGES`) need a Play Console declaration and a clear in-app
disclosure. Passing the build does not mean passing review.
