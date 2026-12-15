# Keystore, fingerprints and Secrets (using Codespaces)

CI needs a keystore in **PKCS12** format. Sketchware keystores are often **BKS**,
which cannot be used here. Either convert, or create a new one.

> Do the work below in a **throwaway Codespace or a local machine**, never inside
> a repository folder that is tracked by git, or double-check that `*.jks`, `*.p12`
> and `*.b64` are ignored. Delete the files when you are done.

## 0. Open a terminal
Codespaces: repo, *Code*, *Codespaces*, *Create codespace*. Use the terminal at the
bottom. Upload your keystore by dragging it into the Explorer panel.
Without Codespaces you can run the same commands locally if a JDK is installed
(`keytool` ships with the JDK).

Work in a folder outside the repo, for example:
```bash
mkdir -p ~/keys && cd ~/keys   # then upload the keystore here
```

## 1. See what is inside (alias and type)
```bash
keytool -list -v -keystore mykey.jks
```
You will see the **alias name**, the **keystore type** (JKS, PKCS12 or BKS) and the
fingerprints. The alias is what you put in `KEY_ALIAS`.

## 2. Get the SHA-1 / SHA-256 fingerprints
```bash
keytool -list -v -keystore mykey.jks -alias YOUR_ALIAS | grep -E "SHA1|SHA256"
```
Uses:
- Compare with **Play Console, Setup, App signing**. The *upload key certificate*
  fingerprint must match your keystore, or Play rejects the upload.
- Register the SHA-1/SHA-256 in Firebase or Google Sign-In if you use them.

## 3. Convert to PKCS12
JKS to PKCS12:
```bash
keytool -importkeystore \
  -srckeystore mykey.jks -srcstoretype JKS \
  -destkeystore release.p12 -deststoretype PKCS12 \
  -srcalias YOUR_ALIAS -destalias YOUR_ALIAS
```
BKS to PKCS12 needs the BouncyCastle provider jar (`bcprov-jdk18on`):
```bash
keytool -importkeystore \
  -srckeystore mykey.bks -srcstoretype BKS \
  -providerpath bcprov.jar -providerclass org.bouncycastle.jce.provider.BouncyCastleProvider \
  -destkeystore release.p12 -deststoretype PKCS12
```
Use the **same password** for store and key if you can. PKCS12 treats them as one.

## 4. Or create a brand-new PKCS12 keystore
```bash
keytool -genkeypair -v -storetype PKCS12 -keystore release.p12 \
  -alias upload -keyalg RSA -keysize 2048 -validity 10000
```
If Play App Signing is on and you lost the old upload key, a new key is possible
through Play Console's **upload key reset** (support request). If it is off, a new
key means a **new app listing**.

## 5. Verify the fingerprint did not change
```bash
keytool -list -v -keystore release.p12 -alias YOUR_ALIAS | grep -E "SHA1|SHA256"
```
It must be identical to step 2 when you only converted the format.

## 6. Encode to Base64 for the secret
```bash
base64 -w 0 release.p12 > release.b64
```
Open `release.b64`, select all, copy. Do not share this text anywhere else.

## 7. Add the GitHub Secrets (private repo)
Repository, **Settings, Secrets and variables, Actions, New repository secret**:

| Secret | Value |
|---|---|
| `KEYSTORE_BASE64` | content of `release.b64` |
| `KEYSTORE_PASSWORD` | keystore password |
| `KEY_ALIAS` | alias from step 1 |
| `KEY_PASSWORD` | key password (same as the store password for PKCS12) |

(Optionally via CLI: `gh secret set KEYSTORE_BASE64 < release.b64`. In Codespaces
the default token may lack permission for secrets, so the web UI is the safe way.)

## 8. Clean up
```bash
shred -u release.b64 release.p12 mykey.jks 2>/dev/null || rm -f release.b64 release.p12 mykey.jks
```
Delete the Codespace afterwards. Keep your **offline backup** of the original
keystore and the passwords.

## Common mistakes
- Wrong alias (case-sensitive).
- Different store and key passwords on a PKCS12 file.
- Using the app-signing key instead of the **upload key** (check Play Console).
- Committing `release.p12` or `release.b64`. Check with `git status` before every commit.
