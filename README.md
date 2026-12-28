# MindLoom for Obsidian — AI Mind Map, Flowchart, Swimlane & Smart Table Studio

> **官网 / Official Website**: [mindloom.hesperosai.com](https://mindloom.hesperosai.com/) · **中文官网 / 解决方案**: [mindloom.hesperosai.com/zh/](https://mindloom.hesperosai.com/zh/) · **国内加速站**: [mindloom.sukli.top](https://mindloom.sukli.top/)
>
> **Closed-source Plugin Notice / 闭源插件说明**: MindLoom is a **closed-source** commercial plugin distributed as compiled release artifacts (`main.js`, `manifest.json`, `styles.css`). This public repository hosts official releases, documentation, and the issue tracker only. Official Obsidian Community Plugin reviewers may request read-only access to the dedicated review snapshot repository upon submission.

MindLoom is an all-in-one local-first visual workspace for **Obsidian** (and standalone desktop): **20-layout Mind Maps**, **63-shape Pro Flowcharts** (Mermaid / PlantUML split pane), **Linked Swimlane Whiteboards**, and **7-View Smart Tables** (`.table.md` with Gantt timelines, Kanban & formulas), plus **Zotero Assistant** research bridge and 93+ templates.

**MindLoom** 是专为 **Obsidian** 与独立桌面打造的本地优先四合一空间视觉工作室：**AI 思维导图（20 种布局）**、**63 图形专业流程图（Mermaid / PlantUML 分栏）**、**联动泳道白板**与 **7 视图多维表格（`.table.md`，含交互甘特排期与公式）**，支持 XMind/幕布无损导入、Zotero 文献矩阵同步与 120Hz 丝滑拖拽。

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
- **Official Website (EN / 中文)**: [https://mindloom.hesperosai.com/](https://mindloom.hesperosai.com/) · [https://mindloom.hesperosai.com/zh/](https://mindloom.hesperosai.com/zh/)
- **Hesperos Ecosystem**: [Hesperos Home](https://hesperosai.com/) · [Zotero Assistant](https://za.hesperosai.com/) · [WikiLoom (Free Open-Source)](https://github.com/hesperos-lab/wikiloom) · [WePress](https://wepress.sukli.top/)
- **Support Email**: support@hesperosai.com
