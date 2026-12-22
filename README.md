# econ-research-orchestrator

[![Agent Skill](https://img.shields.io/badge/Format-Agent%20Skill-0A66C2?style=flat-square)](#)
[![Domain](https://img.shields.io/badge/Domain-Economics%20Research-2E7D32?style=flat-square)](#)
[![Models](https://img.shields.io/badge/Model%20Library-47%20Canonical%20Models-6C757D?style=flat-square)](#)
[![Playbooks](https://img.shields.io/badge/Econometrics-DID%20%7C%20IV%20%7C%20FE%20%7C%20Mechanism-1A5F7A?style=flat-square)](#)

> An end-to-end, human-in-the-loop **Agent Skill** for full-lifecycle economics research — uniting structured theoretical modeling, modern causal inference & econometrics playbooks, data engineering & FAIR/TIER replication governance, and publication-grade academic writing.
>
> 面向经济学全流程科研的人机协作 **Agent Skill**：整合结构化理论建模、现代因果识别与计量实证手册（DID / IV / FE / 机制分析 / 数据清洗 / Stata 模板与复现规范）以及顶级期刊风格学术写作与审稿回复工作流。

---

## Credits & Acknowledgments | 借鉴与致谢

This project explicitly draws inspiration from and builds upon ideas and frameworks from the following projects:

本项目在设计与编写过程中明确借鉴并使用了以下开源项目与框架的理念与内容，特此点名致谢：

- **[anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill)** (`https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill.git`)
  — Inspired the anti-defensive scholarly framing discipline: removing unnecessary self-undermining filler while preserving legitimate scientific hedging and evidence bounds.
- **Academic Humanizer**
  — Adapted into [`references/04-academic-humanizer-econ.md`](references/04-academic-humanizer-econ.md) (Economics Edition) for Layer 0 narrative architecture, AI-tell detection/removal (Layers 1–5), and funding proposal discipline (Layer 6).
- **pAI-Econ v1.5**
  — Referenced for structured theoretical modeling, entailment verification ledgers, and human-in-the-loop modeling gates.

---

## What's Inside | 仓库内容

Total: **95 skill files** (~0.96 MB), UTF-8 encoded, verified zero broken internal links and zero hardcoded credentials.

| Path | Count | Description |
| :--- | :---: | :--- |
| [`SKILL.md`](SKILL.md) | 1 | Core skill manifest, standing rules, mode routing table, and Phases A–E workflow |
| `references/` | 11 | Standing rules, theory pipeline, empirical methodology, Academic Humanizer (Econ Edition), model library index, review/rebuttal, modern DID / IV / FE / Mechanism playbooks, data engineering & Stata/agent ops |
| `assets/model_library/` | 47 | Canonical economic models across microeconomics, IO, trade, spatial equilibrium, and human capital / labor |
| `assets/prompts/` | 31 | Stage prompts, `empirical-companion` modules, entailment ledger, and quality gates (`Gate 1`–`Gate 6`, `Gate EC`) |
| `assets/templates/` | 5 | `state.json`, `verification_record.json`, `academic-econ.tex`, and author style guides |

---

## Installation | 安装使用

### Option 1: Clone into your local skills directory
```bash
git clone https://github.com/LiuBAIYUAN97/econ-research-orchestrator.git ~/.agents/skills/econ-research-orchestrator
```

### Option 2: Direct download
Download this repository into your agent's global skills folder (e.g., `~/.agents/skills/econ-research-orchestrator/` on macOS/Linux or `C:\Users\<User>\.agents\skills\econ-research-orchestrator\` on Windows).

### Common Triggers | 常用触发场景
- English: topic discovery, literature positioning, canonical model matching, `empirical-companion`, causal identification, DID / IV / FE / mechanism analysis, Stata code, academic humanizer, referee simulation, R&R rebuttal, cold-start replication.
- 中文：`经济学全流程科研`、`选题定位`、`理论建模`、`实证伴随模型`、`因果识别`、`DID`、`工具变量`、`固定效应`、`机制分析`、`数据清洗`、`Stata代码`、`论文润色`、`去AI味`、`审稿模拟`、`R&R回复`、`复现包`。

---

## Standing Rules Highlights | 核心规范

1. **Zero Unverified Citations** — Never fabricate citations, DOIs, page numbers, or institutional facts.
2. **Zero Unverified Claims** — Separate algebra verification from entailment verification (`verification_record.json`).
3. **Data Privacy & Claim Labeling** — Classify institutional claims explicitly; never upload restricted microdata.
4. **Evidence-Bound Writing** — Never alter numbers, equations, or citations during editing, and never hide identification-critical diagnostics.
5. **5-Item Output Contract** — Conclusion, Rule/Spec Applied, Exact Pointer, Missing/Unverified Items, and Next Human Decision Gate.
