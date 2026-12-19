# BS Sync

Folder synchronization for Windows, with changes you can review before applying them. **Free for personal and business use.**

## Download

**[Download BS Sync 3.2.1 for Windows x64](https://github.com/hypersh/BSsync_releases/releases/tag/v3.2.1)** — opens the release page; download `BS_Sync321.exe` from its assets.

[Release notes and SHA-256 checksum](https://github.com/hypersh/BSsync_releases/releases/tag/v3.2.1) · [Latest release](https://github.com/hypersh/BSsync_releases/releases/latest) · [Official website](https://tools.bsbiotec.com/bs-sync.php)

Installer: `BS_Sync321.exe` · 13,549,280 bytes · Tested on Windows 11 x64 · English and Korean interface

3.2.1 fixes analysis stopping with "transfer bundle missing, damaged or incomplete" on very large folders; just analyze again after updating.

English · [한국어](README.ko.md)

## Start in three steps

1. **Install and choose your language.** Open **BS Sync 3**, then select **English** or **한국어** at the top right.
2. **Choose folders A and B and a mode.** Use **Sync** for changes in both directions, **Mirror** to make one folder match the other, or **Backup** to copy new and changed files without deleting anything.
3. **Analyze, review, then run.** Conflicts are pre-selected to the later-modified side and marked "auto"; change any of them to **Use A**, **Use B**, **Delete both**, or **On hold**. Check proposed deletions before selecting **Run sync**, **Run mirror** or **Run backup**.

For a first run, try a small test folder. [Read the Quick Start](docs/QUICK_START.md) for the choices, preserved copies, recovery locations, and download verification.

## Choose the right mode

| Mode in the app | What it does |
|---|---|
| **Sync** | Applies verified changes in both directions, including known deletions. Independent changes on both sides are pre-selected by modification time and wait for your confirmation; the engine itself never decides by timestamp alone. |
| **Mirror** | Makes the destination match the selected source, A → B or B → A. **Destination-only files and folders are deleted.** Excluded items remain protected. |
| **Backup** | Copies new and changed files from the selected source. Nothing on the destination is deleted. |

**Nothing is silently overwritten:** a file that would be replaced or deleted is kept in the same folder as `name [B보존 YYYYMMDD-HHMM].ext` — the side you did not choose in Sync, or a destination file changed separately in Mirror and Backup. Preserved copies are never synced or deleted; remove them yourself when no longer needed.

BS Sync verifies copied contents and records unfinished operations for recovery. Sync and Backup keep previous versions; Mirror lets you choose. 3.2.0 also adds wildcard exclusions (`*.tmp`, `~$*`, `docs/private/*`), a copy re-verification setting, and unattended runs (`BS_Sync.exe --run-task "task"`) that you can register in Windows Task Scheduler.

## Installer signature

The current installer is **not digitally signed**; Windows reports `NotSigned` and may display a warning. Use the official release page above and [verify its SHA-256](docs/QUICK_START.md#verify-the-download). A matching checksum checks the downloaded file, but does not provide a publisher signature. Follow your organization's security policy; do not disable Windows protection to install the app.

## Help and project information

- [Quick Start and FAQ](docs/QUICK_START.md) · [한국어 시작 안내](docs/QUICK_START.ko.md)
- [Report a bug](https://github.com/hypersh/BSsync_releases/issues/new?template=bug_report.yml) — English or Korean is welcome; attachments are optional.
- [English website](https://tools.bsbiotec.com/bs-sync.php) · [한국어 웹사이트](https://tools.bsbiotec.com/ko/bs-sync.php)

This repository hosts installers and user documentation. BS Sync is not open source; the application source is private. Personal and business use are free.
