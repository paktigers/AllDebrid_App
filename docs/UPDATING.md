# Releases and updates

## Why updates install over the old app
Android only installs a new APK over an old one when both are signed with the **same key** and the version number is higher.
This project signs every release with one permanent key (kept in GitHub Secrets) and the version number grows with every build
(`100 + the GitHub run number`). Every signed build is published as a GitHub Release and the app checks it for updates.

## One-time setup (about 5 minutes)
1. Use **one** repository and make it **Public**. The signing key is **not** in the repository, it is in Secrets.
2. Repository > **Settings > Secrets and variables > Actions > New repository secret**, create:
   - `KEYSTORE_PASSWORD` = the password from your private secrets file
   - `KEYSTORE_BASE64`   = the long text from the same file (one line, no spaces)
3. Repository > **Settings > Actions > General > Workflow permissions** > **Read and write permissions** > Save.
4. Upload the project files (all of them, including the hidden `.github` folder) and wait for the build (3 to 6 minutes).
5. Open **Releases**, download `AllDebrid.apk`. **Uninstall any older copy once**, then install. After this you never uninstall again.

Keep a backup of the secrets file. If the key is lost you can create a new one, but then the next install needs one more uninstall.

## Every new version
1. **Edit [`RELEASE_NOTES.md`](../RELEASE_NOTES.md)** with what changed (short bullets: it is shown in the in-app update window and on the Release page).
2. Add a section to [`CHANGELOG.md`](../CHANGELOG.md).
3. Upload the changed files to the **same** repository (**Add file > Upload files**; files with the same path are replaced) and commit.
4. The build starts by itself and creates a Release whose text is: your release notes, an install line, and the list of commits in this build.
5. Open the app: **Update available** appears (or **Settings > Check for updates**). Tap **Download & install**.

## Notes
- Changing only documentation (`docs/**` or any `.md` file) does **not** start a build and does **not** create a Release.
  To build anyway: **Actions > Build APK > Run workflow**.
- Do not delete and recreate the repository: the build number would restart and the app would not offer updates until it is higher than the installed one.
- Without the two secrets the workflow still builds a debug APK, but it cannot update an installed app and no Release is published.
