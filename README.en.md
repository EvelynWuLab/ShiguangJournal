# Shiguang Journal · 拾光手记

**Keep the story behind the hours.** Shiguang Journal is a local Windows diary with manual time entries, weekly and monthly reviews, and an optional floating desktop pet. The app interface is in Simplified Chinese.

**[Download v1.1.0 for Windows x64](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/ShiguangJournal-Setup-v1.1.0-x64.exe)** · [Release notes](https://github.com/EvelynWuLab/ShiguangJournal/releases/tag/v1.1.0) · [中文](README.md)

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

## Installation and data

The installer requires 64-bit Windows and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/). This release is **unsigned**. Compare the file hash with [SHA256SUMS.txt](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/SHA256SUMS.txt) to check download integrity.

Journal data stays on the device.

This repository distributes Windows builds and documentation. The complete application source is not included. For [bug reports](https://github.com/EvelynWuLab/ShiguangJournal/issues), use the sample profile or redact personal information.
