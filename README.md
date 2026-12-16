# Faizan-e-Nazar — Release Repository

Official release and update repository for the **Faizan-e-Nazar Ruqyah Android app**.

This repository is intended to distribute app releases and the supporting update information/resources used by the app. It is separate from the Android application's source code.

## What this repository is for

- Publish versioned Android APK releases.
- Keep release notes and download links in one place.
- Host update metadata and app resources when a release requires them.
- Provide a stable location for the app to check for published updates.

> **Important:** The app can only download and apply updates that its installed update system is configured to recognize. Publishing a file here does not automatically update devices. Confirm that the app's configured metadata URL, file paths, version rules, and integrity checks match the files published in this repository.

## Releases

Open the [Releases page](../../releases) to view available versions and download assets.

Each app release should include:

1. A clear version tag (for example, `v2.2.0`).
2. The APK asset intended for the supported package/application identity.
3. A concise list of changes and fixes.
4. Any required compatibility or migration notes.
5. Checksums (preferably SHA-256) for downloadable files.

Do not rename an APK after publishing it if the app's update configuration depends on that exact filename or URL.

## Publishing a new APK release

1. Build and test the APK using the project's authorized signing key.
2. Confirm the application ID/package name is unchanged.
3. Increase the version code; set the user-facing version name.
4. Calculate a SHA-256 checksum for the APK.
5. Create a GitHub Release with a new version tag.
6. Upload the APK and add release notes, compatibility details, and checksum.
7. Verify the published asset can be downloaded and that the in-app update flow can read the release metadata.

**Signing:** Updates intended to install over an existing app must be signed with the same signing identity as the installed app. Never upload or share private signing keys, keystores, passwords, API tokens, or service-account credentials.

## Resource updates

If the app uses separately hosted resources (such as audio, PDFs, images, or structured content), publish them using the exact paths and metadata expected by the app's resource-update implementation.

Recommended practices:

- Use stable, descriptive filenames and versioned resource manifests.
- Keep unchanged resources at the same path so the app does not need to download them again.
- Publish only new or changed resources where the app's updater supports incremental downloads.
- Include file size and a SHA-256 checksum in update metadata when supported.
- Do not remove older resources until compatibility with supported app versions has been checked.
- Test downloads on a clean install and an existing install before announcing an update.

The exact manifest schema and folder layout must follow the implementation configured in the Android app; this README does not define or replace that schema.

## Suggested release notes format

```markdown
## Faizan-e-Nazar vX.Y.Z

### Added
- New content or features.

### Improved
- Performance, usability, or content improvements.

### Fixed
- Resolved issues.

### Compatibility
- Minimum supported app version / Android version, if applicable.

### Downloads
- APK: attached to this GitHub Release
- SHA-256: <checksum>
```

## User data and privacy

- Do not commit personal user data, private app databases, or user backups.
- Do not commit secrets, credentials, signing keys, or private configuration files.
- Review every file before publishing it publicly.
- Provide only content that you have permission to distribute.

## Support and issue reports

For an issue with installation or updating, include:

- Installed app version.
- Android version and device model.
- A clear description of the issue.
- Relevant error text or a screenshot, with personal information removed.

Do not post passwords, verification codes, private keys, or personal data in public issues.

---

**Faizan-e-Nazar**  
Ruqyah and Islamic content application  
