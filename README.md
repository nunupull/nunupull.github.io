# nunupull.github.io — 本地优先开源工具集门户

[English Version](./README.en.md) · [在线访问门户](https://nunupull.github.io/) · [LLM 索引 (`llms.txt`)](https://nunupull.github.io/llms.txt) · [完整技术参考 (`llms-full.txt`)](https://nunupull.github.io/llms-full.txt) · [GitHub 主页](https://github.com/nunupull)

![nunupull.github.io 开源门户预览卡](./docs/images/social-preview.png)

本仓库托管 `https://nunupull.github.io/` 根站门户与全站机器可读检索资产（`llms.txt`、`llms-full.txt`、`robots.txt`、`sitemap.xml` 与 Schema.org JSON-LD），统一索引 6 个采用 **MIT 协议**、坚持**本地优先（Local-First）与自有密钥直连（BYOK）**原则的公开桌面应用与浏览器扩展，不设账号体系、不建中间转发服、不做付费墙。

## 六个公开 MIT 项目一览

| 领域 | 项目 | 当前版本 | 一句话定位 | 入口 |
| --- | --- | --- | --- | --- |
| 外文网页精读 | **[ContextFlow](https://github.com/nunupull/contextflow)** | `v1.0.6` | 全文语境双语网页翻译扩展，保留 MathJax/KaTeX 公式与排版，支持单击查词原位留痕与本地生词本 | [在线预览](https://nunupull.github.io/contextflow/) · [Releases](https://github.com/nunupull/contextflow/releases) · [llms.txt](https://nunupull.github.io/contextflow/llms.txt) |
| 视频与公开课 | **[SubFlow](https://github.com/nunupull/subflow)** | `v1.0.5` | 无字幕视频实时语音转写（16 kHz AudioWorklet）、碎轴自动字幕按句意重断句及本地音视频 6 格式导出 | [在线预览](https://nunupull.github.io/subflow/) · [Releases](https://github.com/nunupull/subflow/releases) · [llms.txt](https://nunupull.github.io/subflow/llms.txt) |
| 离线光学扫描 | **[OrthoScan（正叶扫描）](https://github.com/nunupull/ortho-scan)** | `v0.7.0` | 零云端、零外部依赖的物理光学与等距几何文档扫描工作台，去手影折痕与红蓝批注并导出约 34 KB 可检索 PDF 1.7 | [在线预览](https://nunupull.github.io/ortho-scan/) · [Releases](https://github.com/nunupull/ortho-scan/releases) · [llms.txt](https://nunupull.github.io/ortho-scan/llms.txt) |
| 离线精读打印 | **[Foreign Press PDF（外刊精读 PDF）](https://github.com/nunupull/foreign-press-pdf)** | `v2.3.0`（Win64 便携包 `v2.2.1`） | 两遍 XeLaTeX/Tectonic 外刊双语精读打印讲义引擎，含当页对齐页边词汇栏、TikZ 导图与 Anki 导出 | [在线预览](https://nunupull.github.io/foreign-press-pdf/) · [Releases](https://github.com/nunupull/foreign-press-pdf/releases) · [llms.txt](https://nunupull.github.io/foreign-press-pdf/llms.txt) |
| 文献梳理与写作 | **[Cure](https://github.com/nunupull/cure)** | `v0.2.0` | 基于 `node:sqlite` WAL 与 Yjs CRDT 的二维无限白板与连续长文实时同步写作应用，含离线手机 PWA 与单容器自托管同步 | [在线预览](https://nunupull.github.io/cure/) · [Releases](https://github.com/nunupull/cure/releases) · [llms.txt](https://nunupull.github.io/cure/llms.txt) |
| 耳机声学调音 | **[Meteor Studio](https://github.com/nunupull/meteor-studio)** | `v1.0.1` | 面向水月雨流星与水解贰式：钛的 32 段双精度 Web Audio PEQ、自动响度对齐盲测、耳道扫频与 Equalizer APO 互斥桥接 | [在线调音台](https://nunupull.github.io/meteor-studio/) · [Releases](https://github.com/nunupull/meteor-studio/releases) · [llms.txt](https://nunupull.github.io/meteor-studio/llms.txt) |

## 开放明文格式协同闭环

六款单一职责工具不绑定私有云数据库，全部通过标准开放文件互通：

- **`.md`**：ContextFlow 生词摘录、SubFlow 课程文稿、Foreign Press PDF 双语讲义与 Cure 连续长文以纯文本流转。
- **`.tsv`**：ContextFlow 与 Foreign Press PDF 导出携带原句双语快照与音标的制表符词汇表，直接导入 Anki。
- **`.srt` / `.vtt` / `.ass`**：SubFlow 输出语义重断句后的双语时间轴字幕。
- **`.pdf`**：OrthoScan 的约 34 KB 可检索 MRC 扫描件与 Foreign Press PDF 打印讲义可直接拖入 Cure 的流式 PDF 阅读器。
- **`.canvas`**：Cure 双向导入导出标准 JSON Canvas 1.0 二维空间布局。
- **`.txt` / `.json`**：Meteor Studio 互通 Equalizer APO、Squiglink、Wavelet 与 Poweramp EQ 调音配置。

## 站点架构与发布方式

- `site/index.html`：静态双语门户页面，内嵌自托管可变字体（`Newsreader`、`IBM Plex Sans`、`JetBrains Mono`）、暖石膏浅色与深炭绿暗色主题切换，以及包含 `CollectionPage`、`ItemList`（6 个 `SoftwareApplication`）和 `FAQPage` 的 Schema.org JSON-LD。
- `llms.txt` 与 `llms-full.txt`：供大模型检索与编程代理直接读取的症状路由表与全量实测技术参考。
- `site/robots.txt` 与 `site/sitemap.xml`：放行主流搜索与 AI 检索爬虫，索引根站与 6 个子站共 21 个规范 URL。
- `.github/workflows/pages.yml`：将 `site/*`、`site/fonts/*`、`llms.txt`、`llms-full.txt` 与 `docs/images/social-preview.png` 聚合至 `_site/` 并通过 GitHub Actions 自动部署至 GitHub Pages。

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。跨项目协作守则与工程纪律见 [ENGINEERING_CONSTITUTION.md](https://github.com/nunupull/nunupull/blob/main/ENGINEERING_CONSTITUTION.md)。
