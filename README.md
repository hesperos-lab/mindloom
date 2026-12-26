# MindLoom for Obsidian

> **Closed-source Plugin Notice / 闭源插件说明**
>
> MindLoom is a **closed-source** commercial plugin distributed as compiled release artifacts (`main.js`, `manifest.json`, `styles.css`). This public repository hosts official releases, documentation, and the issue tracker only. Official Obsidian Community Plugin reviewers may request read-only access to the dedicated review snapshot repository upon submission.

MindLoom brings a fluid outliner, spatial mind map canvas (20 layouts), Kanban & multi-view `.table.md` tables, editable `.flow.md` flowcharts, 18 bilingual templates, and HD export directly into Obsidian.

MindLoom 是面向 Obsidian 的流畅大纲、空间脑图画布（20 种布局）、多维表格（`.table.md`）、流程图（`.flow.md`）与高清导出工作台。

---

## Features / 核心功能

- **Spatial Mind Map Canvas & Outliner**: 20 layouts, freehand/connector styling, swimlanes, ER & architecture diagrams, and smooth keyboard-first editing.
- **Multi-View Tables & Flowcharts**: Native Markdown-backed `.table.md` (Grid / Kanban / Board) and `.flow.md` files that stay 100% readable inside Obsidian.
- **18 Bilingual Templates & HD Export**: Export crisp PNG / SVG / PDF snapshots with local-first fidelity.
- **Cross-Device Support**: Works on Obsidian Desktop & Mobile (`isDesktopOnly: false`).

---

## Required Disclosures (Obsidian Developer Policies)

1. **Closed Source**: MindLoom is proprietary closed-source software. See [LICENSE](./LICENSE).
2. **Local-First Processing**: All canvas rendering, outliner editing, table views, and exports execute locally inside your Obsidian vault. MindLoom does **not** scan or upload unrelated vault notes.
3. **Network Usage**: Network requests occur **only** when you explicitly trigger:
   - End-to-end encrypted online snapshot sharing (client-side encrypted before upload);
   - Optional AI assistance requests configured by you;
   - License activation, account sign-in, or plugin update checks.
4. **Account & Payment Disclosure**: Core local mind-mapping and free features work locally. Optional cloud sharing quotas and Pro features require an account and active license key (`https://mindloom.hesperosai.com`).
5. **Telemetry & Ads**: No third-party ad networks. Zero hidden vault data collection.

### 隐私、网络与付费说明（中文）

1. **闭源声明**：本插件为闭源商业软件，本仓库仅分发编译产物（`main.js`、`manifest.json`、`styles.css`）、说明文档与问题反馈模板。
2. **本地优先**：脑图、大纲、流程图、多维表格与导出均在你本机 Obsidian 库内完成，不会扫描或上传无关笔记。
3. **联网说明**：仅在你主动触发端到端加密分享、AI 辅助、账号登录、授权校验或更新检查时发起网络请求。
4. **账号与订阅**：基础本地功能可免登录体验；更多 Pro 特性与桌面版详见 [mindloom.hesperosai.com](https://mindloom.hesperosai.com)。

---

## Installation / 安装方式

### Option 1: Obsidian BRAT (Recommended for Beta & Auto-Updates)

1. Install **BRAT** from Obsidian Community Plugins.
2. Open **BRAT Settings → Add Beta Plugin**.
3. Enter repository URL: `https://github.com/hesperos-lab/mindloom`
4. Enable **MindLoom** in **Settings → Community Plugins**.

### Option 2: Manual Installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the latest [Releases](https://github.com/hesperos-lab/mindloom/releases).
2. Copy them into `<YourVault>/.obsidian/plugins/mindloom/`.
3. Reload Obsidian and enable **MindLoom** in **Settings → Community Plugins**.

---

## Support & Feedback / 问题反馈

- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/hesperos-lab/mindloom/issues)
- **Website**: https://mindloom.hesperosai.com
- **Support Email**: support@hesperosai.com
