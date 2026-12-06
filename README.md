# 中文简历 ATS 避坑清单与校招/社招单栏模板（Chinese Resume ATS Checklist）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一套专为**国内校招、实习、社招与转行求职者**整理的 **ATS（简历筛选系统）+ HR 6 秒初筛** 实操避坑库：包含 20 条投递前自检清单、36 个高区分度 STAR 量化动词表、3 组真实前后改写对照，以及可直接复制的**单栏无花哨排版 Markdown / JSON 简历模板**。

> 需要**免费 10 秒规则体检**或直接下载 **90+ 套无水印单栏 Word / PDF 简历模板**，可使用在线工具：[棱镜简历 PrismResume](https://prismresume.cn?utm_source=github&utm_medium=readme)（支持免费规则排雷、单栏模板免水印导出）。
>
> - **在线 20 项 ATS 交互自检打分工具（免安装）**：https://poetsc.github.io/chinese-resume-ats-checklist/
> - **在线项目经历 STAR 量化一键体检器（空洞动词/数字缺失检测）**：https://poetsc.github.io/chinese-resume-ats-checklist/bullet-checker.html
> - **A4 单栏可在线编辑打印 PDF 模板**：https://poetsc.github.io/chinese-resume-ats-checklist/print-template.html
> - **Gitee 国内镜像仓库**：https://gitee.com/sammiller/chinese-resume-ats-checklist

---

## 目录

- [1. 为什么投了 50 份简历全「已读不回」？](#1-为什么投了-50-份简历全已读不回)
- [2. 20 条投递前自检清单（ATS + HR 6 秒视角）](#2-20-条投递前自检清单ats--hr-6-秒视角)
- [3. 3 组高频真实改写前后对照](#3-3-组高频真实改写前后对照)
- [4. 36 个高区分度 STAR 量化动词库](#4-36-个高区分度-star-量化动词库)
- [5. 可直接复制的单栏模板](#5-可直接复制的单栏模板)
- [6. 常见排版与导出雷区](#6-常见排版与导出雷区)
- [7. License](#7-license)

---

## 1. 为什么投了 50 份简历全「已读不回」？

国内中大厂（北森、Moka、飞书招聘、BOSS 直聘解析引擎）普遍采用 **ATS 结构化解析 + HR 6 秒初筛**：

1. **双栏 / 进度条 / 图标简历导致解析错位**：文字被拆成乱序碎片，核心技术栈和实习时间解析失败。
2. **经历全是「职责说明书」而非「产出证明」**：堆砌「负责 / 参与 / 协助 / 熟悉」，没有交代痛点、动作和结果。
3. **应届生把课程项目写成实验报告**：开头写「Java 课程设计」「大作业」，结尾写「学到了很多」，缺乏真实业务语境与验证数据。

---

## 2. 20 条投递前自检清单（ATS + HR 6 秒视角）

完整逐条勾选版见：[checklists/hr-6sec-self-check.md](checklists/hr-6sec-self-check.md)。核心 8 条必查：

- [ ] **单栏结构**：全文单栏、无复杂嵌套表格、无文本框拼接，导出 PDF 后全选复制文字顺序 100% 正常。
- [ ] **页数控制**：应届生与 3 年以内社招严格 **1 页 A4**；资深研发/管理岗不超过 2 页。
- [ ] **去技能进度条**：删除「Java 85% / Python ★★★★☆」这类无意义图形，直接按「熟练掌握 / 熟悉 / 了解」分层。
- [ ] **去学生腔抬头**：把「XX 课程设计 / 毕业设计」改为真实项目功能名 + 角色（如「校园二手交易平台 · 后端核心开发」）。
- [ ] **每段有卡点痛点**：先说明当时卡在什么问题（如并发超卖、报表查询慢、转化率低），再写解决方案。
- [ ] **可验证数字收尾**：无上线业务数据时，可用**本地压测 QPS/RT、对比实验准确率、答辩排名、真实用户试用数**替代。
- [ ] **文件命名规范**：统一命名为 `姓名-应聘岗位-学校/工作年限-电话.pdf`，避免 `新建文档(3).pdf`。
- [ ] **零低级错别字**：检查 `MySQL`、`JavaScript`、`TypeScript`、`Spring Boot`、`Redis` 等专业词大小写。

---

## 3. 3 组高频真实改写前后对照

### 场景 A：应届生课程项目（技术岗）
- **原写法（秒拒）**：做了校园电商课程设计，使用 Spring Boot 和 MySQL 实现了用户登录和商品增删改查，学到了很多后端知识。
- **改写后（工程感）**：**校园二手交易平台（后端开发）** — 针对秒杀场景下库存超卖问题，基于 Redis Lua 脚本 + 乐观锁重构扣减链路，并通过 RabbitMQ 异步削峰下单；JMeter 本地 500 并发压测下接口 P99 耗时由 620ms 降至 85ms，实现零超卖。

### 场景 B：应届生校园活动 / 非技术岗（运营 / 产品）
- **原写法（空洞）**：负责学院公众号日常运营，参与撰写推文和活动宣传，提升了同学们的关注度。
- **改写后（数据化）**：**学院新媒体矩阵运营（主笔）** — 针对迎新季推文打开率低（< 8%）问题，重构「新生避坑清单」系列选题并统一首图视觉模板；单月产出 12 篇内容，平均打开率提升至 19.4%，带动迎新社群 3 天新增 480+ 人。

### 场景 C：转行 / 跨岗经历翻译
- **原写法（不匹配）**：在传统制造业担任项目助理，负责整理每周报表、对接供应商并协助老板安排会议。
- **改写后（可迁移能力）**：**供应链与项目推进专员** — 梳理 14 家核心供应商交付节点，用 Excel + PowerQuery 搭建自动化周报看板，将每周人工汇总耗时从 4 小时压缩至 25 分钟，准时交付率由 86% 提升至 95%。

---

## 4. 36 个高区分度 STAR 量化动词库

把简历里泛滥的「负责 / 参与 / 协助 / 完成」替换为更精准的动词：

| 场景类别 | 推荐替换动词 | 适用示例 |
|---|---|---|
| **架构与开发** | 主导设计、重构、搭建、封装、落地、治理 | 主导重构订单状态机，将核心接口 RT 降低 42% |
| **性能与排障** | 定位、排查、压测、削峰、降本、提速 | 定位慢 SQL 与索引失效问题，峰值 CPU 下降 35% |
| **产品与增长** | 拆解、验证、迭代、拉新、促活、转化 | 拆解注册漏斗 3 处流失点，首日激活率提升 11% |
| **数据与分析** | 清洗、建模、归因、复盘、监控、预警 | 搭建渠道归因看板，识别 2 个低 ROI 投放位 |
| **协作与推进** | 推动、统筹、串联、对齐、沉淀、规范 | 统筹研发/测试/运营 3 方排期，提前 4 天上线 |
| **研究与实验** | 复现、对比、消融、调优、评估、验证 | 完成 4 组消融实验，在公开基准集上 F1 提升 3.2% |

---

## 5. 可直接复制的单栏模板

- **A4 单栏可在线编辑打印 HTML 模板（直接浏览器打印导可选中 PDF）**：[docs/print-template.html](docs/print-template.html)（[在线打开](https://poetsc.github.io/chinese-resume-ats-checklist/print-template.html)）
- **应届生 / 无大厂实习通用单栏模板（Markdown）**：[templates/single-column-grad-resume.md](templates/single-column-grad-resume.md)
- **程序员 / 研发岗单栏模板（Markdown）**：[templates/single-column-dev-resume.md](templates/single-column-dev-resume.md)
- **产品经理 / 增长岗单栏模板（Markdown）**：[templates/single-column-pm-resume.md](templates/single-column-pm-resume.md)
- **JSON Resume 中文结构化模板**：[templates/ats-resume-schema.json](templates/ats-resume-schema.json)

如果你习惯直接用 Word / PDF 排版，也可以在 [棱镜简历（prismresume.cn）](https://prismresume.cn?utm_source=github&utm_medium=templates) 免费选用 **90+ 套单栏无水印模板** 并做 10 秒规则排雷。

---

## 6. 常见排版与导出雷区

1. **禁止截图转 PDF**：图片型 PDF 无法被 ATS 提取文本，等于白投。
2. **中文字体统一**：优先使用思源黑体 / 微软雅黑 / 苹方，正文字号 `9.5pt–10.5pt`，行距 `1.25–1.4`，页边距 `1.2cm–1.6cm`。
3. **重点信息靠左对齐**：HR 视线呈 F 型扫描，时间右对齐、公司/项目/岗位名称左对齐加粗。

---

## 7. License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Fork、Star 或提 PR 补充更多岗位的真实改写案例。
