# LawSearch · 中国大陆法律法规检索

一款**完全离线**的**中国大陆法律法规**阅读器，覆盖 **4,628 部**法规、约 **17 万条**条文，
支持中文全文检索、收藏与阅读位置记忆。无需联网即可使用全部功能。

> **数据范围 / Scope**：仅收录**中国大陆**（中华人民共和国）法律法规、司法解释及部门规章，
> **不包含**香港特别行政区、澳门特别行政区及台湾地区法规。
> **Mainland China only** — does NOT include Hong Kong SAR, Macau SAR, or the Taiwan region.

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Android-blue)
![Laws](https://img.shields.io/badge/laws-4%2C628-brightgreen)
![Articles](https://img.shields.io/badge/articles-167%2C878-brightgreen)
![Scope](https://img.shields.io/badge/laws-Mainland%20China%20only-red)
![License](https://img.shields.io/badge/code-Apache--2.0-blue)

---

## 下载

| 平台 | 仓库 | 状态 |
|---|---|---|
| **Android** | [LawSearch-Android](https://github.com/geydan81-ship-it/LawSearch-Android) | ✅ v1.1.3RC |
| **Windows 桌面版** | [LawSearch-Desktop](https://github.com/geydan81-ship-it/LawSearch-Desktop) | 🚧 开发中（macOS 风格 UI，Windows 应用） |

> 各平台独立维护，互不依赖。法规数据在两端保持一致。

> **关于桌面版**：它是 **Windows 应用**，只是采用 macOS 风格的界面设计，
> **不需要 macOS 系统**。

---

## 数据范围

本应用收录的是**中国大陆**（中华人民共和国）的法律、行政法规、司法解释等规范性文件。

| | 类别 | 部数 |
|---|---|---:|
| ✅ 包含 | 宪法 | 8 |
| ✅ 包含 | 法律 | 439 |
| ✅ 包含 | 行政法规 | 876 |
| ✅ 包含 | 司法解释 | 551 |
| ✅ 包含 | 部门规章 | 2,754 |
| ❌ **不包含** | 香港特别行政区法律 | — |
| ❌ **不包含** | 澳门特别行政区法律 | — |
| ❌ **不包含** | 台湾地区法规 | — |

数据来源：[国家法律法规数据库](https://flk.npc.gov.cn/)（全国人大常委会办公厅主办）。

---

## 特性

### 📚 完整的离线法规库

- **4,628 部**法规、约 **17 万条**条文，全部随应用打包
- 分类：宪法 8 / 法律 439 / 行政法规 876 / 司法解释 551 / **部门规章 2,754**
- 按「编 / 分编 / 章 / 节 / 条」完整还原层级结构，支持章节折叠
- 首次安装后完全离线，**无任何后台网络请求**

### 🔍 中文全文检索

中文没有空格分词，而 Android 的 SQLite 只提供 `simple` 分词器（按空格切分）。
本项目在入库前把文本预分词成**二元组**（bigram）：

```
「船舶优先权」 → 「船舶 舶优 优先 先权」
```

查询时把整个词的二元组放进同一个短语（要求相邻且有序）：

```
("船舶 舶优 优先 先权")
```

排序不依赖数据库的 rank，而是自行打分：
完整短语命中 > 连续二元组长度 > 覆盖率 > 位置加成。

此外还有：

- **同序容错**：查询词打错导致 0 命中时，自动降级为「各二元组全部出现」，结果标记为模糊匹配
- **单字提示**：单字（「船」「法」）在 bigram 索引里召回率不足 1%，会提示改用二字词

### 🎨 界面

- **液态玻璃**（Liquid Glass）视觉效果：实时背景模糊 + 折射
- 支持自定义壁纸（从设备相册选择）
- 阅读器支持字号调节、章节折叠、深色模式

### ⭐ 其他

- 条文级 / 整部法规级收藏
- 阅读进度记忆（自动记录最后阅读位置）
- 搜索历史
- 时效性判定（有效 / 已修改 / 已被修订 / 已废止）

---

## 数据

| 项目 | 数值 |
|---|---:|
| 法规总数 | 4,628 部 |
| 条文总数 | 167,878 条 |
| 正文汉字数 | 19,862,116 字 |

数据经过系统性质量审计，报告见各仓库的 `docs/` 目录：

- 数据质量报告（结构审计、已知缺陷清单）
- 宪法数据专项审计
- 重复法规检测（按正文指纹判重）

---

## 数据来源

法规文本来源于：

- **[国家法律法规数据库](https://flk.npc.gov.cn/)**（全国人大常委会办公厅主办）
- 经开源项目 **[LawRefBook/Laws](https://github.com/LawRefBook/Laws)** 整理为结构化格式

**版权说明**：根据《中华人民共和国著作权法》第五条，本法不适用于
「法律、法规，国家机关的决议、决定、命令和其他具有立法、行政、司法性质的文件，
及其官方正式译文」。因此法规文本不受著作权保护，可自由使用与传播。

**注意**：法规文本可能存在收录滞后、解析误差或遗漏，**不构成法律依据**。
涉及实际法律事务，请以国家法律法规数据库的官方文本为准。

---

## 开源协议

| 部分 | 协议 |
|---|---|
| 代码 | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)（各仓库各自维护 `LICENSE`） |
| 法规数据 | 官方文献，不受著作权保护（见上节） |
| 第三方组件 | 见各仓库 `NOTICE` |

---

## 作者

- GitHub：[@geydan81-ship-it](https://github.com/geydan81-ship-it)
- B 站：[673364404](https://space.bilibili.com/673364404)

---

## 免责声明

本项目仅供**学习、查阅与研究**使用，不构成法律意见，不能替代专业法律咨询。
涉及实际法律问题，请咨询执业律师或以[国家法律法规数据库](https://flk.npc.gov.cn/)的官方文本为准。

本项目**仅覆盖中国大陆（中华人民共和国）法律法规**，不适用于香港特别行政区、
澳门特别行政区及台湾地区。

---

## English

**LawSearch** is a **completely offline** reader for **laws and regulations of
Mainland China** (中华人民共和国法律法规), covering **4,628 statutes** and
**167,878 articles**.

### Scope

**Mainland China only.** Does **not** include the laws of Hong Kong SAR,
Macau SAR, or the Taiwan region.

| | Category | Count |
|---|---|---:|
| ✅ | Constitution | 8 |
| ✅ | Statutes (法律) | 439 |
| ✅ | Administrative regulations (行政法规) | 876 |
| ✅ | Judicial interpretations (司法解释) | 551 |
| ✅ | Departmental rules (部门规章) | 2,754 |
| ❌ | Hong Kong SAR laws | — |
| ❌ | Macau SAR laws | — |
| ❌ | Taiwan region statutes | — |

### Platforms

| Platform | Repository | Status |
|---|---|---|
| **Android** | [LawSearch-Android](https://github.com/geydan81-ship-it/LawSearch-Android) | ✅ v1.1.3RC |
| **Desktop** (Windows) | [LawSearch-Desktop](https://github.com/geydan81-ship-it/LawSearch-Desktop) | 🚧 In development |

> The desktop version is a **Windows application** with a macOS-style UI —
> it does **not** require macOS.

### Features

- **Fully offline** — no network requests, no account, no tracking
- **Chinese full-text search** via bigram tokenization on SQLite FTS4
- Themed UI (Liquid Glass on Android, macOS-style on Desktop)
- Bookmarks, reading progress, search history
- Statute validity status (in force / amended / revised / repealed)

### Data source

- **[National Laws and Regulations Database](https://flk.npc.gov.cn/)**
  (国家法律法规数据库), maintained by the NPC Standing Committee of the PRC
- Structured by **[LawRefBook/Laws](https://github.com/LawRefBook/Laws)**

Per **Article 5 of the Copyright Law of the PRC**, laws, administrative
regulations and other documents of a legislative, administrative or judicial
nature are **not protected by copyright**.

> The texts may contain transcription errors or outdated versions. This project
> **does not constitute legal advice**. Always refer to the official database
> for authoritative texts.

### License

Code: [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) ·
Data: official documents, not subject to copyright ·
Third-party notices: see each repository's `NOTICE`.

### Author

- GitHub: [@geydan81-ship-it](https://github.com/geydan81-ship-it)
- Bilibili: [673364404](https://space.bilibili.com/673364404)
