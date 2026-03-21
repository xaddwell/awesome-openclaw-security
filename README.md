# OpenClaw Security Measurement (Public Evidence Bundle)

<div align="center">

<strong>A public evidence index for OpenClaw ecosystem security measurement.</strong>

![Coverage](https://img.shields.io/badge/coverage-all%20configured%20sources-success)

</div>

Language: **English** | [Chinese](README_CN.md)

This repository curates **public evidence pages and short explanations** for OpenClaw security research. It is designed for readers who want to understand what kinds of risks, incidents, and defenses have been discussed in the ecosystem without reading raw collection output.

## Table of Contents

- [Start Here](#start-here)
- [Security Categories](#security-categories)
- [Security Incident Overview](#security-incident-overview)
- [Data Sources](#source-profiles)
- [Quick Links](#quick-links)
- [Security Notice](#security-notice)

## Quick Links

- **Start with the overview**: [`README.md`](README.md) - Category map and entry point
- **Browse by topic**: [`categories/`](categories) - Grouped by security theme rather than by crawler source

<a id="start-here"></a>
## Start Here

- Start with **Security Categories** for the full map; each category now includes direct subcategory entrypoints.
- Open subcategory links to read complete title lists and jump to evidence URLs.
- Use **Data Sources** to inspect source-level scope, sampling, and evidence characteristics.
- Short glossary: `CVE` = public vulnerability record, `GHSA` = GitHub security advisory, `exposed endpoint` = an internet-facing service, `promotion event` = a public post that spreads or advertises an OpenClaw-related tool or workflow.

<a id="security-categories"></a>
## Security Categories (with Subcategories)

Category pages group evidence by security theme and provide source coverage.

### Registry / Supply Chain
- Subcategories: Registry Inventory, Cross-source Linkage
- Sources: Registry + Version Archive, Moltbook, GitHub Ecosystem
- Category page: [Registry / Supply Chain](categories/skills-registry-and-versioning.md)
- Subcategory entries:
  - **[Registry Inventory](categories/subcategories/registry_supply_chain-registry_inventory.md)** (`48,404` records)
    - Datasets: `ClawHub Skills Registry Entries`, `ClawHub Skill Version Records`
  - **[Cross-source Linkage](categories/subcategories/registry_supply_chain-cross_source_linkage.md)** (`19,776` records)
    - Datasets: `Potential Cross-Source Security Linkages`, `GitHub Issue Discussions`

### Exposure / Misconfiguration
- Subcategories: Exposed Endpoints
- Sources: Exposure Signals
- Category page: [Exposure / Misconfiguration](categories/exposed-endpoints-and-misconfigurations.md)
- Subcategory entries:
  - **[Exposed Endpoints](categories/subcategories/exposure_misconfig-exposed_endpoints.md)** (`419,592` records)
    - Datasets: `Network Exposure Observation Records`

### Advisories / Vulnerabilities
- Subcategories: Official Disclosures, Incident Reports, Moltbook + GitHub Security Risk Signals
- Sources: Moltbook, GitHub Ecosystem, Reports + CVE
- Category page: [Advisories / Vulnerabilities](categories/advisories-and-vulnerabilities.md)
- Subcategory entries:
  - **[Official Disclosures](categories/subcategories/advisories_vulnerabilities-official_disclosures.md)** (`153` records)
    - Datasets: `NVD CVE Disclosure Records`, `GitHub Security Advisories`
  - **[Incident Reports](categories/subcategories/advisories_vulnerabilities-incident_reports.md)** (`4,854` records)
    - Datasets: `Public Security Incident Reports`, `Incident Observable Evidence`
  - **[Moltbook + GitHub Security Risk Signals](categories/subcategories/advisories_vulnerabilities-social_risk_signals.md)** (`11,913` records)
    - Datasets: `Moltbook Security-Risk Posts (High Confidence)`, `GitHub Security Event Records`

### Propagation / Behavior
- Subcategories: Community Posts, Promotion Events
- Sources: Moltbook, Community Channels
- Category page: [Propagation / Behavior](categories/community-propagation-and-promotion.md)
- Subcategory entries:
  - **[Community Posts](categories/subcategories/propagation_behavior-community_posts.md)** (`562,541` records)
    - Datasets: `Community Security Discussion Posts`, `Moltbook General Posts`
  - **[Promotion Events](categories/subcategories/propagation_behavior-promotion_events.md)** (`1,884` records)
    - Datasets: `OpenClaw Promotion Signal Records`

### Academic Evidence
- Subcategories: Paper Topics
- Sources: OpenClaw Papers
- Category page: [Academic Evidence](categories/literature-and-academic-evidence.md)
- Subcategory entries:
  - **[Paper Topics](categories/subcategories/academic_evidence-paper_topics.md)** (`286` records)
    - Datasets: `OpenClaw Paper Records`


<a id="security-incident-overview"></a>
## Security Incident Overview

Definition: each value is the number of evidence records in the current public snapshot.

- Incident and investigation report records: `83`
- CVE disclosure records linked to OpenClaw-related risks: `91`
- GitHub security event records: `11,539`
- Moltbook high-confidence risky-operation post records: `374`
- Observed exposed endpoint records: `419,592`
- Exposed endpoint records with leaked-credential signals: `130,253`
- Exposed endpoint records that appear reachable without authentication: `3`

### Metric Definitions

- **Incident and investigation report records**: Count of cleaned incident-level records from public investigation/report sources.
- **CVE disclosure records linked to OpenClaw-related risks**: Count of public CVE disclosure records linked to OpenClaw ecosystem risks.
- **GitHub security event records**: Count of records from GitHub security event streams (advisories/events/discussions).
- **Moltbook high-confidence risky-operation post records**: Count of Moltbook posts that match high-risk security-operation rules with high confidence.
- **Observed exposed endpoint records**: Count of endpoint records in public exposure-observation datasets.
- **Exposed endpoint records with leaked-credential signals**: Count of exposed-endpoint records carrying leaked-credential signals.
- **Exposed endpoint records that appear reachable without authentication**: Count of exposed-endpoint records that appear reachable without authentication.

<a id="source-profiles"></a>
## Data Sources


### Source 1: ClawHub Skills Registry + Version Archive

- Public record count: `48,404`

Sources:
- clawhub.ai
- github.com/openclaw/skills
- github.com/openclaw/clawhub

---

### Source 2: Moltbook Social Platform

- Public record count: `562,115`

Sources:
- moltbook.com/api/v1/
- github.com/moltbook/api
- huggingface.co/datasets/TrustAIRLab/Moltbook

---

### Source 3: GitHub OpenClaw Ecosystem

- Public record count: `49,191`

Sources:
- github.com/openclaw/openclaw
- GitHub Security Advisories (GHSA)
- security-tagged issues and commit

---

### Source 4: Public Security Incident Reports

- Public record count: `5,036`

Sources:
- NVD and public CVE disclosures
- Third-party public security research reports

---

### Source 5: Other Community Channels

- Public record count: `3,768`

Sources:
- OpenClaw Discord
- Reddit / X / Telegram / Hacker News

---

### Source 6: Network Exposure Observations

- Public record count: `419,592`

Sources:
- Public exposure observation data sources

Regional Top Samples:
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

### Source 7: OpenClaw Paper Evidence

- Public record count: `286`

Sources:
- arXiv / DOI / OpenAlex

---

<a id="security-notice"></a>
## Security Notice

This repository is for defensive measurement and academic research. Do not use listed artifacts for unauthorized activities.
