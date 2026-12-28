# My Notes

My Notes is a personal notebook for Android and the web. It brings rich-text notes, daily reflections, project logs, and Bible study into one application. Each workspace organizes information around a different unit of work, from a single diary entry to a project report spanning multiple days.

[Download the latest Android release](https://github.com/du-52/MyNotes-releases/releases/latest) · [Browse all releases](https://github.com/du-52/MyNotes-releases/releases)

This repository distributes Android APKs through GitHub Releases. The application source and build pipeline are maintained separately.

## Workspaces

| Workspace | What you can do |
| --- | --- |
| Notes | Organize notes in folders and combine formatted text, checklists, images, and tables in a single document. |
| Diary | Write reflections by date and revisit earlier entries in the diary overview. |
| Work | Log activity by project, review entries over a selected period, and export a report as DOCX, PDF, or Markdown. |
| Bible | Search Scripture, follow reading plans, and listen to passages through audio playlists. |

## Install on Android

**Minimum system version** Android 7.0 (API 24)

**Application ID** `com.lynn.mydailynotes`

1. Open the [latest release](https://github.com/du-52/MyNotes-releases/releases/latest) on your Android device.
2. Under **Assets**, download the file named `MyNotes_vX.Y.Z.apk`. The ZIP and TAR archives contain repository files and cannot be installed on Android.
3. Open the APK and follow the Android installation prompts. If prompted, allow the browser or file manager you used to install the APK.
4. Launch **My Notes** and sign in.

To upgrade, open the newer APK on the same device and select **Update**. Leave the existing installation in place so Android can retain its local data.

## System architecture

The Android app and progressive web app (PWA) share a React interface built with Vite. Capacitor packages the web build for Android and connects it to native features such as notifications, file access, and sharing.

### Editing and synchronization

The client follows the Model–View–ViewModel (MVVM) pattern. React views render application state and dispatch actions to Zustand ViewModels. The ViewModels coordinate domain models, local storage, and cloud operations. Tiptap provides the rich-text editor.

When a note is saved without connectivity, the client queues the pending change locally. Once connectivity returns, the sync process retries queued operations. If a conflict requires a decision, the app presents it for review. **An offline save stays on that device until synchronization succeeds.**

### Account access

Firebase Authentication identifies the signed-in user. Cloud Firestore stores account records under `users/{uid}/{collection}/{document}`. Firestore rules check that the authenticated user ID matches the account path and that the requested collection is explicitly allowed.

## Android update discovery

The Android client queries the [GitHub Releases API](https://api.github.com/repos/du-52/MyNotes-releases/releases/latest) for the latest published release. It compares the major, minor, and patch numbers with the installed version and looks for an APK whose filename matches the tag.

| Release field | Expected format | Example |
| --- | --- | --- |
| Git tag | `vX.Y.Z` | `v1.0.224` |
| APK asset | `MyNotes_vX.Y.Z.apk` | `MyNotes_v1.0.224.apk` |

A newer tag alone is insufficient. The client offers an update only when it also finds the matching APK and its download URL. The current Android client reads this information directly from GitHub Releases and does not use `version.json`.
