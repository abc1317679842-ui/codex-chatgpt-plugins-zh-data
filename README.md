# Codex / ChatGPT 插件市场中文数据库 | Plugin Marketplace Chinese Dataset

[中文](#中文) · [English](#english) · [JSON](plugins.json) · [CSV](plugins.csv) · [校验清单 / Manifest](manifest.json)

## 中文

这是一份独立整理的静态简体中文数据快照，面向 **Codex / ChatGPT 插件市场汉化、插件检索、目录导航和第三方开发**。它不是可安装插件，也不需要任何 API Key。

- **6,957** 个实际官方详情链接对应的唯一插件 ID，覆盖公开网页目录的 **21** 个分类。
- 6,947 条独立译文、6 条原生中文、4 条品牌缩写或含义部分待确认（逐条标记）。
- 每条数据保留原始名称、中文显示名称、原始短简介、中文短简介、原始分类键、中文分类、官方链接和采集时间。
- 采集时间：2026-12-28 23:40（北京时间）。版本：`2026-12-28.snapshot.1`。
- 不含详情页长文、示例提示词、插件程序、安装器、私密信息或第三方历史译文；未覆盖登录状态、桌面专有类别等其他差异目录。

### 使用方式

| 文件 | 用途 |
|---|---|
| [plugins.json](plugins.json) | 程序化处理，按插件 ID 精确匹配 |
| [plugins.csv](plugins.csv) | UTF-8 BOM，方便 Excel / 表格软件查看 |
| [manifest.json](manifest.json) | 版本、采集范围、计数及 SHA-256 文件校验 |
| [NOTICE.md](NOTICE.md) | 来源、权利和维护边界 |

字段：`plugin_id`、`name_original`、`display_name_zh`、`description_original`、`description_zh`、`categories`、`categories_zh`、`source_url`、`captured_at`、`translation_status`。

中文显示名称是保留原品牌加中文用途的展示标签，不宣称所有品牌都有官方中文名。推荐优先以实际 ID 匹配；英文原文可作为备用匹配键。同名插件可能有不同 ID。

```js
const plugins = require('./plugins.json');
const byId = new Map(plugins.map(item => [item.plugin_id, item]));
// byId.get(pluginId)?.description_zh
```

本仓库只提供静态数据快照，欢迎开发者基于数据自行开发；不承诺后续更新或维护第三方插件。原始目录资料归相应权利方，使用前请阅读 [NOTICE](NOTICE.md)。

## English

An independent Simplified Chinese bilingual **static dataset** for the Codex / ChatGPT plugin marketplace. Intended for localization, plugin discovery, search indexes, catalog tools and third-party development. No installable plugin or API key required.

- **6,957** unique plugin IDs verified against actual public directory detail links across **21** categories.
- 6,947 records with independent Chinese translations, 6 originally Chinese, 4 marked as brand-only or partially unresolved.
- Original names and short descriptions are retained alongside Chinese display labels, translated short descriptions, categories, source URLs, capture time and translation status.
- Captured on December 28, 2026 at 15:40 UTC. Snapshot version: `2026-12-28.snapshot.1`.
- Covers public web directory records only, not every desktop or signed-in listing; no long detail-page descriptions, prompt examples, binaries or installers.

### Files and usage

[plugins.json](plugins.json) is the structured dataset; [plugins.csv](plugins.csv) is the UTF-8 BOM spreadsheet-friendly equivalent. [manifest.json](manifest.json) contains the counts, scope and integrity hashes. Prefer matching by `plugin_id`; the original text can serve as a fallback. Bilingual display labels are not necessarily official Chinese brand names.

This is a one-time snapshot, not an officially affiliated OpenAI project, an executable plugin, or a commitment to ongoing maintenance. See [NOTICE.md](NOTICE.md) for sources and reuse boundaries.

**Keywords:** Codex 插件汉化、ChatGPT 插件市场、中文插件数据库、简体中文、插件目录、plugin marketplace, plugin catalog, Chinese localization, zh-CN, i18n, bilingual dataset, JSON, CSV, OpenAI, Codex, ChatGPT.
