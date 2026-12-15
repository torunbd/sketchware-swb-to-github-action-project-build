# Step-by-step

## A. Prepare the Sketchware project
1. Open your project in **Sketchware Pro**.
2. Open **Java/Kotlin Manager** (project menu). Use **Create new** or **Import file**
   to add every custom Java class you rely on (activities, adapters, services,
   receivers). Whatever sits in `data/files/java` is copied **as is** and treated as
   the real code.
3. Make sure `AndroidManifest` injections and `proguard-rules.pro` are filled in as
   you want them. They are read from the backup.
4. **Back up** the project. You get a `.swb` file.

## B. Ask the AI
1. Open a chat that accepts file uploads.
2. Upload the `.swb`.
3. Paste the prompt from [../PROMPT.md](../PROMPT.md).
4. Wait for the ZIP and read the **assumptions and limitations list** carefully.

## C. Put it on GitHub (private repo)
1. Create a **private** repository.
2. Upload the ZIP contents. The root must contain `settings.gradle`, `build.gradle`,
   `gradle.properties`, `app/` and `.github/`.
   - **Browser upload limit:** about 100 files per upload. Upload in several
     batches, or use GitHub Desktop or git.
   - The `.github` folder is hidden on some phones. Use a PC if you cannot see it.
3. Do **not** upload keystores.

## D. Signing and build
Follow [03-keystore-and-signing.md](03-keystore-and-signing.md), then:
**Actions, then Android Release, then Run workflow**. Download the **AAB** and
`mapping.txt` from the artifacts. Keep `mapping.txt` for every release (needed
for crash de-obfuscation).

## E. Release hygiene
- Increase `versionCode` for every upload. Play does not accept the same code twice.
- Test on a real device first.
- Check DEX metrics ([04-play-25-percent-rule.md](04-play-25-percent-rule.md)).

## Updating the repo without Codespaces
If your Codespaces quota is used up: use **GitHub Desktop**, plain **git** on a PC or
Termux, or the **github.dev** web editor (press `.` on the repo page).
```bash
git clone https://github.com/USER/REPO.git && cd REPO
find . -mindepth 1 -maxdepth 1 ! -name '.git' ! -name '*.jks' -exec rm -rf {} +
unzip -o /path/to/project.zip
git add -A && git commit -m "Update project" && git pull --rebase origin main && git push origin main
```
