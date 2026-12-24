# Shiguang Journal · 拾光手记

**Keep the story behind the hours.** Shiguang Journal is a local Windows diary with manual time entries, weekly and monthly reviews, and an optional floating desktop pet. The app interface is in Simplified Chinese.

**[Download the latest Windows x64 release](https://github.com/EvelynWuLab/ShiguangJournal/releases/latest)** · [Installation and verification](#installation-and-verification) · [中文](README.md)

Choose the `.exe` file under **Assets** on the release page. [Download v1.4.2 directly (default.exe)](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.4.2/default.exe)

![The daily journal shows three activities, a diary entry and progress toward a weekly goal](daily.jpg)

## Start your journal

1. On the welcome screen, enter a nickname, choose a badge and pick a pet. No online account is required.
2. Select **开启手记** to start. Write a note about your day, or choose **新建主题** to log an activity and its duration.
3. Click your pet and choose **开启桌宠**. It can float on the desktop after you close the journal window. Drag it to move it or click to return to today’s entry.

Each day can hold up to six activities. You can also just write a note. A note-only day counts toward journal days without affecting the average for timed days.

[Review your week](review.jpg), compare time by category, or [connect two keywords](links.jpg) to a particular entry and save a follow-up question.

## Export and import

- Export weekly and monthly reviews to Word, annual summaries to Excel and individual activities to CSV.
- For a full JSON backup, finish pending drafts and select **数据与备份 → 导出完整备份**. Keep the file private.
- To restore a backup, use **数据与备份 → 导入备份**. It creates a separate profile and preserves your current one.

The [sample profile](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/sample-week.json) is optional. Import it to explore the fictional entries shown in the screenshots.

## Installation and verification

Shiguang Journal runs on 64-bit Windows. Before updating, export a full backup and quit the app and desktop pet. The v1.4.2 installer checks for the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and asks for permission to install it online if needed.

### Verify the v1.4.2 installer

The unsigned [v1.4.2 installer](https://github.com/EvelynWuLab/ShiguangJournal/releases/tag/v1.4.2) is listed as `default.exe` on GitHub and is 22,682,624 bytes. Open PowerShell in the download folder and compare the resulting hash with the SHA-256 below. This value applies only to v1.4.2.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\default.exe"
```

```text
4babe25c2dd0cd9e7b0f67ea9b9c9ac04fd9a24515530b852c2b61901fc62691
```

Journal data stays on the device.
This repository distributes Windows builds and documentation. The complete application source is not included. For [bug reports](https://github.com/EvelynWuLab/ShiguangJournal/issues), use the sample profile or redact personal information.
