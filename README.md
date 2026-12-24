# 拾光手记 · Shiguang Journal

**记下时间，也记下这一天。** 拾光手记是一款带有**桌面悬浮萌宠**的 Windows 本地日记。给阅读、写作和散步记下时间，再留一句手记。周末回看时，能看到时间花在哪里，也能想起当时在琢磨什么。

**[下载 Windows x64 最新版](https://github.com/EvelynWuLab/ShiguangJournal/releases/latest)**　·　[安装与校验](#安装与校验)　·　[English](README.en.md)

在发布页的 **Assets** 下选择 `.exe` 安装包。[直接下载 v1.4.2（default.exe）](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.4.2/default.exe)

![拾光手记的每日页面，左边是当天的三项记录与手记，右边是当日合计和本周进度](daily.jpg)

## 第一次打开拾光手记

1. **给自己取个昵称。** 在「欢迎来到拾光手记」页面输入昵称，选一枚喜欢的徽章，再挑一只陪伴你的萌宠。
2. **点「开启手记」。** 进入「每日手记」，随手写一句今天想记住的话。也可以点「新建主题」，给阅读、写作或运动填上时长。
3. **把萌宠带到桌面。** 点击萌宠，选择「开启桌宠」。关掉手记窗口，它仍会悬浮在桌面上。拖动就能换位置，点击可回到今日记录。

无需注册在线账号。每天最多记六项，完整记录会自动保存。只写手记也算记录一天，不影响计时日均值。

## 回看时间，也找回当时的想法

**时光回顾**　按周、月或年度查看投入，设置目标，比较各个主题的用时。写回顾时，可以翻看每天留下的手记。

**关联笔记**　读完文献，给这一条阅读记录连上「样本选择」和「结论差异」，再记下想追问的问题。下次读到类似的研究，就能接着上次的思路往下想。

**桌面伙伴**　给萌宠换装、陪它玩，让它在你学习、写作时陪在一旁。

| [每周回顾](review.jpg) | [关联笔记](links.jpg) |
| :---: | :---: |
| [![每周回顾与主题分布](review.jpg)](review.jpg) | [![两个关键词关联到一条阅读记录](links.jpg)](links.jpg) |

<sub>上图来自 v1.1.0 内置界面，使用虚构的「小满」示例档案。点击小图可查看原图。</sub>

## 记录导出与导入

| 想做什么 | 在哪里操作 |
| --- | --- |
| 备份或换电脑 | 右上角「数据与备份」→「导出完整备份」，保存 JSON 文件。导出前请先补全草稿。 |
| 恢复已有记录 | 「数据与备份」→「导入备份」，选择 JSON 文件，导入为独立档案，保留原有记录。 |
| 分享回顾或分析用时 | 周、月回顾可导出 Word，年度汇总可导出 Excel，事项明细可导出 CSV。 |

<details>
<summary>想先看看回顾效果？这里有一份可选示例</summary>

下载 [示例档案](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/sample-week.json)，从「数据与备份」导入。进入独立的「小满」档案，选择 2026 年 12 月 18 日，点「查看周回顾」。首次使用可以直接记录自己的生活，无需下载示例。

</details>

## 安装与校验

拾光手记适用于 64 位 Windows。更新前建议先导出完整备份，然后退出手记和桌宠，运行安装包。v1.4.2 会检测 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/zh-cn/microsoft-edge/webview2/)，如果缺少该组件，会先询问你是否联网安装。

### v1.4.2 安装包校验

[拾光手记 v1.4.2](https://github.com/EvelynWuLab/ShiguangJournal/releases/tag/v1.4.2) 的安装包在 GitHub 上名为 `default.exe`，大小为 22,682,624 字节。安装包未做数字签名。可在下载目录打开 PowerShell，运行下面的命令，将输出中的 Hash 与下方 SHA-256 比对。此校验值仅对应 v1.4.2。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\default.exe"
```

```text
4babe25c2dd0cd9e7b0f67ea9b9c9ac04fd9a24515530b852c2b61901fc62691
```

此仓库提供 Windows 发行包、示例和说明，未包含完整工程源码。

## 反馈

欢迎在 [Issues](https://github.com/EvelynWuLab/ShiguangJournal/issues) 里说说你最想改进的一个细节。报告故障时，请附上 Windows 版本和复现步骤。手记与备份可能包含个人信息，请使用示例档案复现，或把截图里的私人内容遮住。
