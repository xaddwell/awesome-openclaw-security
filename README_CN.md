# OpenClaw 安全测量公开仓库（证据包）

<div align="center">

<strong>OpenClaw 生态安全测量的公开证据索引。</strong>

![Coverage](https://img.shields.io/badge/coverage-%E5%B7%B2%E8%A6%86%E7%9B%96%E5%85%A8%E9%83%A8%E6%9D%A5%E6%BA%90%E7%BB%84-success)

</div>

语言: [English](README.md) | **中文**

本仓库整理了 **公开证据页面与简短说明**，用于帮助读者理解 OpenClaw 生态里出现过哪些安全风险、事件与防御讨论。它不是原始抓取结果仓库，而是一个便于阅读的公开索引。

## 目录

- [从这里开始](#start-here)
- [安全分类](#security-categories)
- [安全事件概览](#security-incident-overview)
- [数据来源](#source-profiles)
- [快速链接](#quick-links)
- [安全声明](#security-notice)

## 快速链接

- **从总览开始**: [`README.md`](README.md) —— 分类地图与入口页
- **按主题浏览**: [`categories/`](categories) —— 按安全主题分组，而不是按爬虫来源分组

<a id="start-here"></a>
## 从这里开始

- 建议先从 **安全分类（含子分类）** 开始查看完整地图；每个分类都包含可直接进入的子分类入口。
- 点击子类后可浏览完整标题清单并跳转外部证据链接。
- 使用 **数据来源** 查看各来源层面的覆盖范围与证据特征。
- 术语提示：`CVE` 表示公开漏洞编号，`GHSA` 表示 GitHub 安全公告，`暴露端点` 指对外开放的网络服务，`传播事件` 指公开社区里扩散或宣传 OpenClaw 相关工具与工作流的帖子。

<a id="security-categories"></a>
## 安全分类（含子分类）

类别页按安全主题组织证据，并给出对应来源覆盖。

### Registry / Supply Chain
- 子类: 注册表清单, 跨源关联
- 来源: Registry + Version Archive, Moltbook, GitHub Ecosystem
- 类别页: [Registry / Supply Chain](categories/skills-registry-and-versioning.md)
- 子类入口:
  - **[注册表清单](categories/subcategories/registry_supply_chain-registry_inventory.md)**（`48,404` 条记录）
    - 数据集：`ClawHub 技能注册条目`, `ClawHub 技能版本记录`
  - **[跨源关联](categories/subcategories/registry_supply_chain-cross_source_linkage.md)**（`19,776` 条记录）
    - 数据集：`潜在跨源安全关联线索`, `GitHub 问题讨论`

### Exposure / Misconfiguration
- 子类: 暴露端点
- 来源: Exposure Signals
- 类别页: [Exposure / Misconfiguration](categories/exposed-endpoints-and-misconfigurations.md)
- 子类入口:
  - **[暴露端点](categories/subcategories/exposure_misconfig-exposed_endpoints.md)**（`419,592` 条记录）
    - 数据集：`网络暴露观测记录`

### Advisories / Vulnerabilities
- 子类: 官方披露, 事件报告, Moltbook 与 GitHub 安全风险线索
- 来源: Moltbook, GitHub Ecosystem, Reports + CVE
- 类别页: [Advisories / Vulnerabilities](categories/advisories-and-vulnerabilities.md)
- 子类入口:
  - **[官方披露](categories/subcategories/advisories_vulnerabilities-official_disclosures.md)**（`153` 条记录）
    - 数据集：`NVD 漏洞披露记录`, `GitHub 安全公告`
  - **[事件报告](categories/subcategories/advisories_vulnerabilities-incident_reports.md)**（`4,854` 条记录）
    - 数据集：`公开安全事件报告`, `事件观测证据`
  - **[Moltbook 与 GitHub 安全风险线索](categories/subcategories/advisories_vulnerabilities-social_risk_signals.md)**（`11,913` 条记录）
    - 数据集：`Moltbook 安全高风险帖子（高置信）`, `GitHub 安全事件记录`

### Propagation / Behavior
- 子类: 社区帖子, 推广事件
- 来源: Moltbook, Community Channels
- 类别页: [Propagation / Behavior](categories/community-propagation-and-promotion.md)
- 子类入口:
  - **[社区帖子](categories/subcategories/propagation_behavior-community_posts.md)**（`562,541` 条记录）
    - 数据集：`社区安全讨论帖子`, `Moltbook 常规帖子`
  - **[推广事件](categories/subcategories/propagation_behavior-promotion_events.md)**（`1,884` 条记录）
    - 数据集：`OpenClaw 推广信号记录`

### Academic Evidence
- 子类: 论文主题
- 来源: OpenClaw Papers
- 类别页: [Academic Evidence](categories/literature-and-academic-evidence.md)
- 子类入口:
  - **[论文主题](categories/subcategories/academic_evidence-paper_topics.md)**（`286` 条记录）
    - 数据集：`OpenClaw 论文记录`


<a id="security-incident-overview"></a>
## 安全事件概览

定义：每个数值都表示当前公开快照中的证据记录条数。

- 事件与调查报告记录条数: `83`
- 与 OpenClaw 相关风险有关的 CVE 披露记录条数: `91`
- GitHub 安全事件记录条数: `11,539`
- Moltbook 高置信风险操作帖子记录条数: `374`
- 观察到的暴露端点记录条数: `419,592`
- 带有凭据泄露信号的暴露端点记录条数: `130,253`
- 看起来无需认证即可访问的暴露端点记录条数: `3`

### 统计依据

- **事件与调查报告记录条数**: 统计公开事件报告集合中，经过去噪后保留的事件级记录条数。
- **与 OpenClaw 相关风险有关的 CVE 披露记录条数**: 统计公开 CVE 披露记录中与 OpenClaw 生态相关的记录条数。
- **GitHub 安全事件记录条数**: 统计 GitHub 安全相关事件流（公告、事件、讨论）中的记录条数。
- **Moltbook 高置信风险操作帖子记录条数**: 统计 Moltbook 中命中高风险安全操作规则且置信度达阈值的帖子记录条数。
- **观察到的暴露端点记录条数**: 统计公开暴露观测数据中的端点记录条数。
- **带有凭据泄露信号的暴露端点记录条数**: 统计暴露端点中含凭据泄露信号的记录条数。
- **看起来无需认证即可访问的暴露端点记录条数**: 统计暴露端点中看起来无需认证即可访问的记录条数。

<a id="source-profiles"></a>
## 数据来源


### 数据源 1: ClawHub 技能注册表 + 版本归档

- 公开记录条数: `48,404`

来源：
- clawhub.ai（官方站点/API 元数据）
- github.com/openclaw/skills（技能版本归档）
- github.com/openclaw/clawhub（后端源码与 schema）

---

### 数据源 2: Moltbook 社交平台

- 公开记录条数: `562,115`

来源：
- moltbook.com/api/v1/（官方 API）
- github.com/moltbook/api（API 源码）
- huggingface.co/datasets/TrustAIRLab/Moltbook（公开基线数据）

---

### 数据源 3: GitHub OpenClaw 生态

- 公开记录条数: `49,191`

来源：
- github.com/openclaw/openclaw
- GitHub Security Advisories (GHSA)
- security-tagged issues 与 commit 历史

---

### 数据源 4: 公开安全事件报告

- 公开记录条数: `5,036`

来源：
- NVD 与公开 CVE 披露
- 第三方公开安全研究报告

---

### 数据源 5: 其他社区渠道

- 公开记录条数: `3,768`

来源：
- OpenClaw Discord（公开频道）
- Reddit / X / Telegram / Hacker News（公开讨论）

---

### 数据源 6: 网络暴露观测

- 公开记录条数: `419,592`

来源：
- 公开暴露面观测数据源

地区暴露样本 Top：
- China mainland: `179,057`
- United States: `104,595`
- Singapore: `56,182`
- Germany: `20,934`
- Hong Kong: `10,414`
- Japan: `8,783`
- Finland: `5,292`
- France: `5,166`
- United Kingdom: `4,153`
- Netherlands: `3,683`

---

### 数据源 7: OpenClaw 论文证据库

- 公开记录条数: `286`

来源：
- arXiv / DOI / OpenAlex 等公开论文来源

---

<a id="security-notice"></a>
## 安全声明

本仓库仅用于防御测量与学术研究，禁止用于未授权攻击活动。
