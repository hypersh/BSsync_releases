# BS Sync Quick Start

[Download 3.2.1 (release page)](https://github.com/hypersh/BSsync_releases/releases/tag/v3.2.1) · [Back to overview](../README.md) · [한국어](QUICK_START.ko.md)

BS Sync runs on Windows x64 and has been tested on Windows 11. Personal and business use are free.

## 1. Install and select a language

Run `BS_Sync321.exe` and open **BS Sync 3**. Choose **English** or **한국어** at the top right while the app is idle. Your choice is remembered. Windows system dialogs use the operating system's language.

The installer is currently unsigned. See [download verification](#verify-the-download) before installing.

## 2. Choose folders and a mode

Select two different folders as **Folder A** and **Folder B**, enter a task name, and review **Exclusions**. Neither folder may be inside the other. Exclusions are separated by commas: a plain name matches exactly, a name with `*`, `?` or `[` is a pattern (`*.tmp`, `~$*`), and a value with `/` is a relative path (`docs/private/*`). New tasks already skip common Windows, Office, partial-download and NAS clutter.

| Mode | Use it when | Deletion behavior |
|---|---|---|
| **Sync** | You work in both folders and want verified changes to flow both ways. | Known deletions can propagate. A deletion conflicting with an independent edit keeps the edited file unless you choose otherwise. |
| **Mirror** | One folder should be the source for the other. Select **A → B** or **B → A**. | **Items present only in the destination are deleted.** Check the direction and exclusions carefully. |
| **Backup** | You want new and changed files copied from a source without deleting anything. | Nothing is deleted on the destination. |

Sync and Backup keep previous versions. In Mirror mode, use **Keep versions before changes** if you want previous versions retained. Select 7, 30, 90 days, or **Keep forever**. **Verify copies** is **Auto (recommended)** by default: copies are read back on local drives and the re-read is skipped on network destinations.

## 3. Analyze, review, and run

Click **Analyze**. In Sync, each conflict is pre-selected to the later-modified side and marked **auto**. Times within 2 seconds, folders and held items wait for your choice. Nothing changes until you run, and you can change any choice:

| Choice | Meaning |
|---|---|
| **Use A** | Apply A's current state. B's different version is kept as `name [B보존 date].ext`. If the item is absent from A, it is removed from B. |
| **Use B** | Apply B's current state. A's different version is kept as `name [A보존 date].ext`. If the item is absent from B, it is removed from A. |
| **Delete both** | Remove the selected item from both folders (moved to previous versions). |
| **On hold** | Keep the item unchanged for this run. |

**All A / All B / Hold all** applies a choice to every selectable row of the current filter on all pages, after showing the expected copies, deletions and preserved files. **Ctrl+A** selects the current page. A folder choice applies to its children; excluded items remain protected. Review the plan, then click **Run sync**, **Run mirror** or **Run backup**. **Open report** shows the full analysis or execution result.

If an item cannot be accessed or changed after analysis, it is held for review. Other independent items may finish, so check whether the result is complete or partial. Fix the reported cause, then analyze again. **Stop** requests a safe stop; a later analysis checks unfinished work before making a new plan.

## Preserved copies

A file that would be overwritten or deleted is renamed in place instead, for example `report.docx` → `report [B보존 20261120-2307].docx`. This happens for the unselected side in Sync, and in Mirror/Backup for a destination file that was changed after the last sync (or, without history, is newer than the source). Preserved copies are always excluded: they are never copied to the other folder and never deleted by Mirror. A folder that still holds a preserved copy is kept. Delete preserved copies yourself when you no longer need them.

## Where records and previous versions live

| Location | Contents |
|---|---|
| `_BS_Sync_Data_v3` **inside each A/B folder** | Folder identity, transferable synchronization history, and from 3.2.0 the `recovery\<replica-id>` folder with retained previous versions. Protected from ordinary actions. |
| `%LOCALAPPDATA%\BS_Sync3` **on this PC** | The local state database, saved tasks, settings, and `reports` folder. |
| The task folder's parent → `_BS_Sync_Recovery` | Previous versions kept by 3.0–3.1. Still recognized and removed after the retention period. |

**Versions / recovery** shows the actual locations and their size. Do not delete these records to clear an error. To back up this PC's app data, close BS Sync and copy the entire `%LOCALAPPDATA%\BS_Sync3` folder. Avoid copying only `bssync.db` while the app is running.

## Unattended and scheduled runs

`BS_Sync.exe --run-task "task name"` runs a saved task without the window: it analyzes, leaves conflicts and errors untouched, runs everything else, and saves the reports. Add `--allow-large-deletes` to permit a large deletion plan, `--report-dir PATH` for another report folder, or `--prefill-by-mtime` to apply the same modification-time pre-selection as the window. Exit codes: **0** complete, **1** partly complete, **2** failed, **3** the database is in use (the app window is open). **Schedule** in the app registers a saved task to run daily in Windows Task Scheduler.

## FAQ

**What happens on the first Sync?** With no prior history, equal contents need no copy. For different contents at the same path, the later-modified side is pre-selected and the other version is preserved when you run. A file found only on one side is copied to the other because an earlier deletion cannot be inferred. Mirror and Backup always follow their selected direction.

**Can I upgrade from 3.0.1, 3.1.x or 3.2.0?** Yes. Install 3.2.1 over it; the installation identity, saved tasks, replica IDs, v3 history, and recovery records are preserved. Do not remove the old database first.

**Why does analysis still take time?** Repeated analysis checks directory listings and file information to detect changes, while reusing unchanged content records. **Deep scan (slow)** reads all contents. File count, storage, antivirus, and network latency affect the time required.

## Verify the download

Download `BS_Sync321.exe` and `BS_Sync321.exe.sha256` from the [3.2.1 release page](https://github.com/hypersh/BSsync_releases/releases/tag/v3.2.1). In PowerShell, from the download folder, run:

```powershell
Get-FileHash -LiteralPath .\BS_Sync321.exe -Algorithm SHA256
```

For 3.2.1, the expected SHA-256 is:

```text
9b9e7d72ec80f31360cfbbc784c3feef41a3ba2ba5a9f49722a49ffc1ef5b47e
```

The installer is 13,549,280 bytes. Uppercase and lowercase hash letters are equivalent. A matching hash checks the file against the published checksum; it does not provide a digital publisher signature. The current installer reports **NotSigned**. If Windows or your organization blocks installation, follow the applicable security policy and keep protection enabled.

For help, [report a bug](https://github.com/hypersh/BSsync_releases/issues/new?template=bug_report.yml) in English or Korean. Issues are public: use dummy filenames and remove private paths, credentials, and personal information. Attachments are optional; original documents and the full app database are not needed for an initial report.
