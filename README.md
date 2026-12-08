# MD Launcher

**Windows x64 · Discover, install, update and open MD Softwares apps**

Developed by **Medo Daabes**.

[Official downloads and release notes](https://github.com/MedoDabess/MD-Launcher-Releases/releases) · [MD Software Studio](https://medodabess.github.io/Ghost-Signature-Releases/#products)

MD Launcher brings MD Softwares apps into one Windows catalog. The first release includes **Ghost Signature**. This guide covers MD Launcher **v1.0.2**.

## 1. Download and install

1. Open the [v1.0.2 release](https://github.com/MedoDabess/MD-Launcher-Releases/releases/tag/v1.0.2) and download the Windows x64 `-setup.exe` from **Assets**.
2. Run the installer and follow its prompts.
3. Open **MD Launcher** from the Start menu. Use **Apps** to find Ghost Signature.

The `.sig` and `latest.json` release assets are used by the in-app updater. The `-setup.exe` is the installer for a first-time installation.

## 2. Catalog and navigation

| Control | What it does |
| --- | --- |
| **Apps** | Shows the full catalog, grouped into Pinned, Installed and Not installed as applicable. |
| **Pinned** | Filters the catalog to apps you have pinned. |
| **Refresh** | Reloads the release catalog and checks Windows for the installed app version. |
| **Search apps** | Filters visible cards by app name. Clear the field to show all matching cards again. |
| **Sort** | Orders apps by name or last updated date within their groups. |
| **Grid / List** | Switches between cards and rows. |
| **Notifications** | Lists available updates for detected installations. |
| **Settings** | Opens appearance, release filters, and Launcher update controls. |
| **App name or card** | Opens the app details, including description, tools, release size, platform and version. |
| **★ / ☆** | Pins or unpins an app. A solid star means it is pinned. |
| **App options (…)** | Shows additional actions for the selected app. Installed apps also show **Uninstall**. |
| **Previous / Next** | Moves between available app details. These buttons are disabled when there is no neighboring app. |
| **Close details (×)** | Closes the app details and returns to the catalog. |

## 3. Install, update, open and uninstall Ghost Signature

| Control | What it does |
| --- | --- |
| **Install** | Downloads the latest stable Windows installer, checks its file size and SHA-256 against the release catalog, then runs the installer. Follow its prompts. |
| **Choose version** | Opens version and installer selectors. Pick a published release, choose the installer, then press **Install**. Enable beta versions in Settings to include available pre-releases. |
| **Open** | Opens the Ghost Signature executable from the installation detected by Windows. |
| **Update** | Downloads and runs the latest stable installer when the catalog reports an available update. |
| **Uninstall** | Asks for confirmation and opens the installed app's Windows uninstaller. The catalog refreshes after the installation is no longer detected. |
| **GitHub ↗** | Opens the public Ghost Signature release repository in your default browser. |
| **Releases ↗** | Opens the full list of published Ghost Signature releases in your browser. |
| **Release notes / View release notes** | Displays the notes for the latest stable release inside the Launcher. |

## 4. Settings and Launcher updates

| Control | What it does |
| --- | --- |
| **Theme** | Uses the system appearance or selects Dark or Light. |
| **Catalog layout** | Sets the same Grid or List view as the catalog toolbar. |
| **Notify me when an installed app has an update** | Shows or hides the update indicator on the notification bell. |
| **Include beta versions and release candidates** | Includes available pre-releases in **Choose version**. **Install** still selects the latest stable release. |
| **Hide community apps** | Filters community entries if available. The initial desktop catalog contains Ghost Signature. |
| **Install new apps as** | Prefers the matching installer format when one is published. MD Launcher uses an available Windows installer if there is no matching asset. |
| **Use default** | Resets the saved install-folder preference. The Windows installer controls the actual destination in this release. |
| **Community GitHub** | Links to the developer’s GitHub profile. **Join Discord** is disabled in this release. |
| **Check for updates** | Checks the official signed update channel for a newer version of MD Launcher. The Launcher also checks automatically on startup and hourly while open. |
| **Install and restart** | Appears when a newer Launcher release is available. Downloads and verifies the signed update, runs it, and restarts the Launcher. |
| **Done / Close settings (×)** | Closes Settings. Preferences are saved as you change them. |
| **Quit MD Launcher** | Closes the desktop app. The Windows title-bar close button also closes the window. |

**Saved preferences for future functionality:** Launcher language, app update scheduling, automatic app installation, batch confirmation, nightly builds, font controls, tray operation, and start on login. They can be saved in v1.0.2. The desktop behavior for those preferences is pending. The catalog can run one installer at a time.

## 5. Troubleshooting

- **A just-installed app still says Install.** Wait for the Windows installer to finish, then press **Refresh**. If the app uses an installation Windows did not register, launch it from the Start menu.
- **The install or update failed.** Read the status message and try **Refresh**. The Launcher stops when an installer fails the size, checksum or signature verification.
- **You want a different Ghost Signature version.** Open the card’s **…** menu and choose **Choose version**. The selected installer determines whether it permits a downgrade.
- **Windows still shows the old icon after reinstalling.** Unpin the old shortcut and pin MD Launcher again from the Start menu.
- **You want to remove MD Launcher itself.** Use **Settings → Apps → Installed apps** in Windows.

## 6. Privacy, verification and release history

MD Launcher checks public release metadata and downloads installers from GitHub. Pin, theme and catalog preferences are stored locally. Installer downloads by the Launcher are checked against the release catalog. Updates to the Launcher are verified using its embedded update-signing public key.

For release notes and downloads, see [all MD Launcher releases](https://github.com/MedoDabess/MD-Launcher-Releases/releases).
