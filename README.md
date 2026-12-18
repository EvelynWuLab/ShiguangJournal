# 拾光手记 · Shiguang Journal

**记下时间，也记下这一天。** 拾光手记是一款带有**桌面悬浮萌宠**的 Windows 本地日记。给阅读、写作和散步记下时间，再留一句手记。周末回看时，能看到时间花在哪里，也能想起当时在琢磨什么。

**[下载 Windows x64 安装包 · v1.1.0](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/ShiguangJournal-Setup-v1.1.0-x64.exe)**　·　[发布说明与校验值](https://github.com/EvelynWuLab/ShiguangJournal/releases/tag/v1.1.0)　·　[示例档案](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/sample-week.json)　·　[English](README.en.md)

![拾光手记的每日页面，左边是当天的三项记录与手记，右边是当日合计和本周进度](daily.jpg)

## 一周以后，除了时长，还能看见什么？

周五那天，文献阅读 1 小时 30 分，论文写作 1 小时 45 分，散步 35 分。三项加起来是 **3 小时 50 分**。再读一遍当天的手记，就能想起这几个小时里发生了什么。

> 终于把三篇文献里的分歧画在了同一张图上。  
> 回家时绕着湖走了一圈，天黑之前看到了月亮。

在「时光回顾」里，这周的 15 项记录合计 17 小时 30 分。写作占了 6 小时 5 分。翻看每天的手记，再写下下周想试的调整，整份回顾可以导出成 Word。

| [每周回顾](review.jpg) | [关联笔记](links.jpg) |
| :---: | :---: |
| [![每周回顾与主题分布](review.jpg)](review.jpg) | [![两个关键词关联到一条阅读记录](links.jpg)](links.jpg) |

<sub>上图来自 v1.1.0 内置界面，使用虚构的「小满」示例档案。点击小图可查看原图。</sub>

## 先试试这五天

1. 在 64 位 Windows 上安装拾光手记。首次打开可以直接创建本地档案，无需注册在线账号。
2. 下载 [sample-week.json](https://github.com/EvelynWuLab/ShiguangJournal/releases/download/v1.1.0/sample-week.json)。在欢迎页选择「从旧版 JSON 备份导入」，或在右上角「数据与备份」选择「导入备份」。示例会成为独立档案。
3. 在「每日手记」选择 **2026 年 12 月 18 日**，点「查看周回顾」。再去「关联笔记」看一下，那天读文献时留下了什么问题。

想从空白页开始，也可以只写一句话。每天最多记六项，没填时长的手记会计入记录天数，且不会拉低计时日均值。

## 记录、回顾与带走数据

- **手动记录**　自定义主题和分类，填写小时与分钟。完整记录自动保存，待补全的事项先留在本机草稿里。
- **周、月与年度**　设置目标，按主题或分类对比时间分布。周一到周日为一周，跨月时也能一起看。
- **关联笔记**　从某次活动出发，连接两个关键词，记下来源、疑问和跟进状态。
- **桌面伙伴**　选一只喜欢的萌宠，给它换装、陪它玩。点击萌宠，选择「开启桌宠」。关掉手记窗口，它仍会悬浮在桌面上。拖动就能换位置，点击可回到今日记录。
- **导出与迁移**　周月回顾可导出 Word，年度汇总可导出 Excel，事项明细可导出 CSV。换机前请用「数据与备份 → 导出完整备份」保存 JSON。待确认的草稿请先补全。

## 安装与校验

此仓库提供 Windows 发行包、示例和说明，未包含完整工程源码。请在 [Releases](https://github.com/EvelynWuLab/ShiguangJournal/releases) 下载 `.exe`。程序需要 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)。

v1.1.0 安装包**未做数字签名**。可在下载目录中打开 PowerShell，检查文件的 SHA-256 是否与下方相同。校验值用于比对文件内容，不能代替发布者签名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\ShiguangJournal-Setup-v1.1.0-x64.exe"
```

```text
e890af5dfeb06ca81c10919b558a7ed248cb2ce8b909f3198a073d88a9a3e924
```

## 反馈

欢迎在 [Issues](https://github.com/EvelynWuLab/ShiguangJournal/issues) 里说说你最想改进的一个细节。报告故障时，请附上 Windows 版本和复现步骤。手记与备份可能包含个人信息，请使用示例档案复现，或把截图里的私人内容遮住。
