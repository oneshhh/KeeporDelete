# Keep or Delete

Keep or Delete is a free photo and video organizer for Windows and macOS. Sort your library, group photos by person, find duplicates, and reclaim storage space. All media processing runs locally, even when you're offline.

## Download Keep or Delete 2.5.9

| Platform | Download | Verify |
| --- | --- | --- |
| Windows 10 or 11 (x64) | [Windows installer · 421 MB](https://github.com/oneshhh/KeeporDelete/releases/download/v2.5.9/Keep-or-Delete-Setup-2.5.9.exe) | [SHA-256](https://github.com/oneshhh/KeeporDelete/releases/download/v2.5.9/Keep-or-Delete-Setup-2.5.9.exe.sha256) |
| macOS on Apple silicon (M-series) | [Mac disk image · 418 MB](https://github.com/oneshhh/KeeporDelete/releases/download/v2.5.9/Keep-or-Delete-2.5.9-arm64.dmg) | [SHA-256](https://github.com/oneshhh/KeeporDelete/releases/download/v2.5.9/Keep-or-Delete-2.5.9-arm64.dmg.sha256) |

Both installers are unsigned. The Mac app is not notarized. If you see a warning, read the [Windows download instructions](#windows) or [Mac troubleshooting steps](#mac-opening-warnings) before proceeding. [Read the release notes](https://github.com/oneshhh/KeeporDelete/releases/tag/v2.5.9).

**Upgrading from 2.5.5 or earlier?** Download and install 2.5.9 manually once. After that, the app can notify you about new releases.

## What's new in 2.5.9

- **Clearer confirmation.** The green **Deleted** message stays visible for at least a second after files move to the Windows Recycle Bin or macOS Trash.
- **Author credit.** Windows and Mac app metadata now credit Vansh Sabharwal.

## Previous improvements in 2.5.8

- **Trash stays out of your way.** Photos and videos moved to Trash disappear immediately from Album and Triage, including when you reopen the folder. Use **Undo** in Triage or restore items in Trash. Files stay in their original folder until you confirm removal.
- **One Album toolbar.** Selection actions appear beside **Sort**. Choose **Done** to bring back the media and people filters.
- **Seek in Triage.** Tap or drag the timeline to skip ahead or replay part of a video or Live Photo. The timeline shows the current time and total duration.
- **Session progress.** When you reopen a folder, a loading screen shows which saved choices and scans the app is restoring.
- **Faster Trash confirmation.** The app skips redundant file checks. A green check appears when the move to the Windows Recycle Bin or macOS Trash succeeds.

## Previous improvements in 2.5.7

- **Smaller downloads.** Compared with 2.5.5, the Windows installer is 27 MB smaller and the Mac disk image is 45 MB smaller. The full-precision AuraFace model, both recognition engines, and FFmpeg are still included.
- **Browse by month.** Drag the scrollbar in People, Duplicates, or Album. Album shows the month and year while you scroll and groups photos under month headings when sorted by date.
- **Folder icons.** The selected folder has a built-in yellow icon on Windows and a blue one on Mac.
- **Update notifications.** Choose **Check for Updates** in the footer to see release notes and download the installer for your computer. You can also choose **Remind Me Later** or **Skip This Version**. You decide when to run the installer.

## Previous improvements in 2.5.5

- **Large-media cleanup:** Album → Large files finds photos over 10 MB and videos over 100 MB. Select a batch and choose Small, Medium or High Quality; verified smaller replacements keep their aspect ratio and metadata, while recoverable originals move to the Recycle Bin.
- **One coordinated library scan:** People and duplicate analysis share one pass over new or changed photos. The shared decoder avoids reopening still images, while exact hashing is skipped for files that have no size-compatible duplicate candidate.
- **Safer library maintenance:** rename the active folder without losing encrypted face groups, duplicate signatures, Trash choices, or resume position. New and changed files are reconciled incrementally.
- **Consistent People visibility:** Album and People use the same saved visibility rules while one-photo fragments remain available to matching and review tools.

Existing current-model face scans, references and confirmed corrections are reused. No full face rescan is required when updating from 2.4.x / 2.5.x.

## Previous improvements in 2.5.4

- **A dedicated Album viewer:** open photos to view them instead of entering triage. Left/Right arrows browse the current sort order and filters; Escape or Back to Album returns to the same grid position. Videos, animated images and paired Live Photos also play in the viewer.
- **Safe browsing:** the viewer has no Keep/Delete actions, and its shortcuts cannot change decisions, triage position or saved progress. Undoing triage decisions is limited to triage.
- **Drag selection:** draw a box from empty Album space to select several files, or from an unselected photo in Select mode. Holding near the top or bottom scrolls through more rows. Ctrl/Command toggles selection, Shift adds, and Escape cancels. Selected files can still be copied or dragged out together.
- **Stable interactions:** background updates wait until viewing or selecting finishes before replacing the grid. Finishing a selection gesture does not accidentally open a photo.
- **Centered navigation:** the top tabs stay centered at half and full width. Window controls use matching icons with a Restore state, and triage Previous/Next controls have equal sizes and matching arrows.

## Previous improvements in 2.5.3

- **A cleaner People view:** one-photo groups are tucked away while remaining in Find More Matches and future grouping. Show them when needed or use Add to People to keep a group visible. Face identity calculations remain unchanged from 2.5.2.
- **Smarter duplicate checks:** compare photos, paired Live Photos and videos. Checks wait for People scanning by default, or start immediately when requested. Saved encrypted signatures reuse unchanged files, and new files are checked automatically while the library is open.
- **Scan progress:** progress bars, elapsed time and approximate time remaining for both People and duplicate scans.
- **People in Album:** find one person's photos or photos containing several selected people together, including faces in one-photo groups.
- **Album selection and copying:** selection mode, Ctrl-click, Shift ranges, Select all shown, Deselect, native Windows file Copy / Ctrl C, drag-out and Send to Trash. Paste copied files in Explorer with Ctrl V.
- **More media filters:** Live Photos, GIFs, WebP and HEIC/HEIF, alongside photos and videos. Video playback displays duration.
- **Clearer Trash actions:** Send unreviewed photos to Trash queues choices without switching away from People. Album and duplicate actions also keep the current page open. Final removal still requires confirmation in Trash.
- **Navigation and windows:** Previous/Next browse without changing decisions; Undo reverses a decision. Album has its own navigation entry, smaller layouts wrap controls, and right-clicking Maximize offers Left half / Right half.
- **Reliable resume:** each folder remembers its choices and current photo by ID, so adding files does not shift your saved place.

Existing current-model 2.4.x / 2.5.x face scans are reused. Newly added files are scanned; these changes do not require a full face rescan or adding current-model references again.

Similar-video suggestions compare duration and three sampled frames. Review the full clip and sound before removing a copy. Paired Live Photos keep their still and motion files linked. Nothing is removed automatically.

## Previous improvements in 2.5.2

- Corrects the average face-signature calculations used when adding photos and combining groups.
- Checks ambiguous matches even when two candidates appear very close, while retaining same-photo and competing-person safeguards.
- Preserves established pose coverage; an experimental ranking change that split confirmed matches is not enabled.
- Prevents saved reference signatures from being mixed across incompatible model versions, including changes that still produce 512-number signatures, with encrypted migration backups.
- Existing current-model scans are reused and regrouped. No full rescan or adding current-model reference photos again is required when updating from 2.4.x or 2.5.x.

The packaged app passed native and portable face-engine checks and encrypted upgrade tests. Nine confirmed same-person pairs remain together and 44 confirmed different-person comparisons remain separate in the local regression. These limited examples do not establish whole-library accuracy or fewer splits in every album.

## Previous improvements in 2.5.1

- Better matching across angles and expressions compares small groups with the closest saved views of a person, with safeguards for competing people and different faces appearing together.
- **Find more matches** searches existing scans for likely split groups. Review the faces, bulk-select results, deselect mistakes, and confirm **Same Person** with the exact unique-photo count.
- **Deselect all** clears your People selection in one step.
- Saved 2.4 and 2.5 scans are regrouped when you reopen the folder. No full rescan or reference-photo re-enrollment is needed for this update. Original media and confirmed corrections are preserved.
- Includes the Windows runtime installer and offline portable fallback introduced in 2.4.1 and 2.4.2.

On a local 514-photo test set, all seven user-confirmed missed-match pairs now join and the group count changes from 94 to 87. This is a limited validation; it does not establish accuracy for every face or library.

## Face recognition improvements in 2.4

- New offline AuraFace recognition uses 512-number signatures and library-wide comparisons to reduce groups split by angle and lighting.
- Same Person corrections remain stable when reopening or regrouping, with exact selected unique-photo counts.
- Grouping retains up to 64 varied signatures per person and accepts up to 12 reference photos.
- The recognition model is included for offline use; the installer is approximately 448 MB.
- **Upgrading from 2.3.1 or earlier requires a one-time face rescan per folder and adding reference photos again.** The previous encrypted face index is backed up before migration. Original photos and videos are preserved.

Recognition can still make mistakes or split difficult faces; accuracy varies with image quality.

## Why I built it

Keep or Delete is made for people who still believe in keeping their memories on local storage. It helps anyone who saves photos and videos on a laptop, maintains a personal backup, or needs a simple way to sort through a large media library and keep only what matters.

The idea came from my own photo backup. Three years of photos had grown to 50 GB and included unnecessary screenshots, memes, and images I no longer needed. Opening and deleting every file manually was slow and frustrating, and I could not find a genuinely free app that solved the problem simply.

Keep or Delete provides a fast Keep/Delete workflow, a browsable Album, optional offline face recognition and people grouping, reel-style video browsing, Apple Live Photo support, and a final Trash review before anything is removed.

## Features

- Fast Keep/Delete decisions with buttons or keyboard shortcuts.
- Album browser and dedicated viewer with people, media-type, date and file-size filters, drag selection, file copying, drag-out and recoverable batch size reduction.
- Optional offline face recognition for finding and grouping people.
- One coordinated People/duplicate scan, with photo, Live Photo and video comparison, enlarged previews and keep selection.
- Apple Live Photo and HEIC/HEIF support.
- Reel-style video browsing.
- Folder storage, saved storage, and reclaimable-space statistics.
- Previous/Next for browsing and Undo for correcting decisions, with per-folder resume.
- Final Trash review before files move to the Windows Recycle Bin or macOS Trash.
- No account, subscription, cloud storage, or media upload required.

## Install

### Windows

Your browser may flag the installer as **uncommonly downloaded**, or Microsoft Defender SmartScreen may show **Windows protected your PC**. This unsigned release can trigger a [reputation warning](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation). That warning alone doesn't mean the file contains malware. Download only from the official release linked above. If your antivirus reports a specific threat, stop and report it.

1. Download `Keep-or-Delete-Setup-2.5.9.exe`. If you saved it to Downloads, you can check the file in PowerShell.

   ```powershell
   (Get-FileHash -Algorithm SHA256 "$HOME\Downloads\Keep-or-Delete-Setup-2.5.9.exe").Hash
   ```

   The result should be `D026318BBA3D86FAE0781ADDF81C2D668DEABA6735FA995AA9D96920DD83171F`. A match confirms that your file matches this release. If it differs, delete the download.
2. Open the installer only if you trust the source and the checksum matches.
3. Keep the default Program Files location or choose another folder.
4. Open **Keep or Delete** from the desktop or Start menu.

To uninstall, open **Windows Settings → Apps → Installed apps**, select **Keep or Delete**, and choose **Uninstall**.

**Updating an existing installation:** Close the app, run the new installer, and keep the current installation location. Your photos and saved app data are preserved. When upgrading from 2.3.1 or earlier, reopen each folder for a one-time face rescan and add your reference photos again. A backup of the previous encrypted face index is saved before migration. Clear Face Data removes both the active index and this backup.

### macOS (Apple silicon)

1. Quit Keep or Delete if it's running. Download and open `Keep-or-Delete-2.5.9-arm64.dmg`.
2. Drag **Keep or Delete** into **Applications**. Choose **Replace** if you're updating.
3. Open **Keep or Delete** from Applications. If macOS blocks it, follow the steps below.

#### Mac opening warnings

**“Keep or Delete is damaged and can’t be opened”** can indicate an incomplete or altered copy. Quit the app, download a fresh disk image from the official release, and run these commands in Terminal. They check the exact 2.5.9 download and open the disk image only if both checks pass.

```sh
cd "$HOME/Downloads" &&
printf '%s\n' '56672fbb98e62732391f73ebee3e7c544e12ed54bfee1c396f57a9e474788848  Keep-or-Delete-2.5.9-arm64.dmg' | shasum -a 256 -c - &&
hdiutil verify "Keep-or-Delete-2.5.9-arm64.dmg" &&
open "Keep-or-Delete-2.5.9-arm64.dmg"
```

If either check fails, stop. Otherwise, drag the fresh copy into **Applications**, choose **Replace**, and try opening it again.

**“Apple cannot verify” or “unidentified developer”** means macOS cannot verify the publisher. If you trust the verified download, use [Apple’s exception for this app](https://support.apple.com/en-us/102445). Try opening the app first, then open Privacy & Security with these Terminal commands.

```sh
open "/Applications/Keep or Delete.app"
open "x-apple.systempreferences:com.apple.preference.security?Privacy"
```

In **System Settings → Privacy & Security**, scroll to **Security**. If **Open Anyway** appears for Keep or Delete, select it and confirm **Open**. Leave system-wide protections enabled.

If the damaged-app message persists, macOS reports malware, or it says the app **will damage your computer**, stop and [report the exact message](https://github.com/oneshhh/KeeporDelete/issues). Include your macOS version and omit personal file paths.

## Privacy

Photos, videos, face templates, names, and tags remain on your computer. Face grouping is optional and processed locally. Confirmed deletions are moved to the Windows Recycle Bin or macOS Trash so they can still be recovered.

By default, the app checks GitHub for new releases once every 24 hours while in use. GitHub receives a web request that includes your IP address. The check sends no media, folder paths, filenames, or face data. To disable it, choose **Check for Updates** in the footer and clear **Check GitHub for updates automatically once a day**.

## Author and license

Keep or Delete was created by Vansh Sabharwal and is distributed under the [MIT License](LICENSE).
