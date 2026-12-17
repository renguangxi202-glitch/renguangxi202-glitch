# Antide — Preventive Medicine × R × Health Economics

<img src="assets/banner.png" alt="Antide — Preventive Medicine · R · Health Economics" width="100%">

[English](#english) | [中文](#中文)

---

## English

### Hi, I'm Antide

I'm a third-year **preventive medicine** undergraduate learning R in public — building small, reproducible projects at the intersection of **causal inference, health economics, epidemiology, health statistics and evidence synthesis**. Everything here starts from a real public dataset (or a bundled teaching dataset), is written as scripted R code, and can be reproduced from scratch with one command.

- **Languages & tools:** R (primary), Stata/SPSS basics, Git & GitHub, Markdown
- **Methods I'm practising:** causal inference (target-trial emulation, propensity-score weighting, IPTW/AIPW, g-computation, E-values), decision-analytic modelling (Markov models, partitioned survival models, cost-effectiveness analysis, probabilistic sensitivity analysis, value of information, budget impact), epidemiological modelling (SEIR ODE models), burden-of-disease metrics (DALY, YLL/YLD, HALE, life tables), complex-survey analysis (NHANES), multivariable modelling, meta-analysis and meta-regression, and R package development (`markovcea`)
- **How I work:** every repository ships a `run_all.R` pipeline, automated sanity checks, CSV result tables, publication-style figures and a bilingual (English + 中文) README

### Featured projects

| Project | Research question | Methods | Headline finding |
|---|---|---|---|
| **[ldct-lung-screening-cea](https://github.com/renguangxi202-glitch/ldct-lung-screening-cea)** | Is annual low-dose CT screening for lung cancer cost-effective? | 4-state Markov model, 25-year horizon, 3% discounting, half-cycle correction, one-way/two-way sensitivity, 2,000-iteration PSA, CEAC & EVPI, GAM-based EVPPI, break-even pricing, scenario and 5-year budget impact analysis | ICER ≈ **US$82,400/QALY**; **69.8%** cost-effective at $100,000/QALY; EVPI **$301/person** (population **$142M**); 5-year net budget impact **$32.5M** |
| **[nhanes-sleep-hypertension](https://github.com/renguangxi202-glitch/nhanes-sleep-hypertension)** | Is sleep duration associated with hypertension among US adults? | NHANES 2017–2018 (n = 4,963), survey design (`svydesign`), weighted Table 1, three-step `svyglm` logistic models, subgroup analyses | **No association after full adjustment** (short sleep OR 0.93, 95% CI 0.78–1.12; long sleep OR 1.03, 0.84–1.26) |
| **[bcg-meta-analysis](https://github.com/renguangxi202-glitch/bcg-meta-analysis)** | Does BCG vaccination prevent tuberculosis, and does latitude modify its effect? | Random-effects meta-analysis (REML + Knapp–Hartung), prediction intervals, leave-one-out, meta-regression, subgroup analysis, Egger/Begg tests, trim-and-fill | Pooled **RR 0.49 (95% CI 0.33–0.73)**, I² = 92.2%; latitude explains **75.6%** of the heterogeneity (RR ratio 0.75 per 10°, p = 0.005) |
| **[nhefs-smoking-cessation-causal](https://github.com/renguangxi202-glitch/nhefs-smoking-cessation-causal)** | Does quitting smoking cause 10-year weight gain? | Target-trial emulation in NHEFS (n = 1,566), 7 estimators (naive, OLS, IPTW-HT, stabilized/truncated IPTW, g-computation, AIPW), SMD balance/overlap diagnostics, 1,000 bootstrap resamples, IPCW missing-outcome sensitivity, E-value, exploratory subgroup AIPW | Adjusted **+3.45 kg** 10-year weight gain (AIPW; 95% CI 2.58–4.49); all adjusted estimators 3.42–3.51 kg vs naive 2.54 kg; max \|SMD\| 0.282 → 0.037; E-value 2.35 |
| **[partitioned-survival-cea](https://github.com/renguangxi202-glitch/partitioned-survival-cea)** | Is adjuvant Levamisole + 5-FU cost-effective for resected stage III colon cancer? | Three-state partitioned survival model on NCCTG trial data, six parametric survival families (`flexsurv`), AIC model selection, 10-year extrapolation, 12 deterministic scenarios, 8-parameter one-way sensitivity analysis | Base-case ICER **$17,624/QALY** (Δcost $13,255; **0.752** QALYs gained); NMB **+$61,953** at $100,000/QALY; 12 scenarios $13,502–$18,762 (cost and utility inputs illustrative) |
| **[seir-vaccination-sim](https://github.com/renguangxi202-glitch/seir-vaccination-sim)** | How much vaccination coverage is needed to stop an outbreak — and what does waiting cost? | Deterministic SEIR ODE model (`deSolve`), leaky vaccine, R₀ 1.5–4, coverage × VE grid (441 simulations), critical coverage, rollout delay 0–120 days | At R₀ 2.5: peak **16.2%** on day 86, final size **89.3%**; critical coverage **75%** at VE 80%; 70% coverage with VE 80% still allows a slow epidemic (9.9%); a 60-day delay cuts infections averted from 99.9% to **64.5%** |
| **[daly-burden-analysis](https://github.com/renguangxi202-glitch/daly-burden-analysis)** | How many healthy life-years are lost — and where? | Chiang life table and YLL/YLD from scratch, discounting & age-weighting scenarios; WHO GHE 2000–2023 panel of 185 countries (LE, HALE, gap); 2023 ambient air-pollution DALYs (WHO `AIR_7`) | China LE 72.1 → 77.9, HALE 63.2 → 68.0, disability gap 8.9 → **9.9 years** (rank 108/185); across countries r(LE, gap) = **0.87**; ambient air pollution **116.8M** DALYs worldwide, China 26.3M (22.5%, 2nd) |
| **[markovcea](https://github.com/renguangxi202-glitch/markovcea)** | Can the Markov CEA workflow be a small, dependency-free R package? | R package (base R only): `run_markov()` with half-cycle correction, discounting and time-varying matrices; `cea_table()`, `efficiency_frontier()`, `ceac()`, `evpi()`; 107 testthat assertions; R CMD check via GitHub Actions | Version 1.1.0 (with a getting-started vignette and [pkgdown docs site](https://renguangxi202-glitch.github.io/markovcea/)), 107/107 tests passing; in the bundled 1,000-draw PSA demo, the new drug has an ICER of **$36,664/QALY** vs standard care, 55.2% probability of being cost-effective at $50,000/QALY, EVPI $14,298/person |

| Causal inference · estimator comparison | Health economics · cost-effectiveness acceptability | Epidemiology · survey-weighted prevalence | Evidence synthesis · forest plot |
|:---:|:---:|:---:|:---:|
| [![Estimator forest plot](assets/nhefs_forest.png)](https://github.com/renguangxi202-glitch/nhefs-smoking-cessation-causal) | [![CEAC and EVPI](assets/ldct_ceac_evpi.png)](https://github.com/renguangxi202-glitch/ldct-lung-screening-cea) | [![Prevalence by sleep duration](assets/nhanes_prevalence.png)](https://github.com/renguangxi202-glitch/nhanes-sleep-hypertension) | [![Forest plot of BCG trials](assets/bcg_forest.png)](https://github.com/renguangxi202-glitch/bcg-meta-analysis) |

All eight projects are **portfolio / learning projects on public or bundled data** — they practise an end-to-end workflow and should not be read as clinical or policy recommendations.

### How each repository is organised

```
<project>/
├── R/            # numbered scripts (01_…, 02_…, …, run_all.R) — one command reproduces everything
├── outputs/
│   ├── tables/   # every number reported in the README, as CSV
│   └── figures/  # 220-dpi PNG figures used in the README
├── tests/        # check_*.R — automated sanity checks on the generated results
├── README.md     # English + 中文: methods, results, limitations, references
└── LICENSE       # MIT
```

```bash
git clone https://github.com/renguangxi202-glitch/<project>.git
cd <project>
Rscript R/run_all.R            # reproduces all tables and figures
Rscript tests/check_*.R        # sanity checks
```

### Open-source R ecosystem I learn from

A reading list of active, well-maintained repositories that shaped how I write R for public health and health economics.

**Health economics & decision modelling**
- [hesim-dev/hesim](https://github.com/hesim-dev/hesim) — health economic simulation modelling and decision analysis
- [n8thangreen/health_economics_R_packages](https://github.com/n8thangreen/health_economics_R_packages) — curated list of health economics R packages
- [giabaio/survHE](https://github.com/giabaio/survHE) — survival analysis for health economic evaluation (frequentist + Bayesian)
- [hesim-dev/rcea](https://github.com/hesim-dev/rcea) — applied cost-effectiveness analysis in R, with worked course materials
- [Excel-R-tutorials/Markov-model-introduction](https://github.com/Excel-R-tutorials/Markov-model-introduction) — Markov models in R for Excel users
- [Health-Economics-in-R/QALY](https://github.com/Health-Economics-in-R/QALY) — discounted cost and QALY calculation
- [Health-Economics-in-R/CEdecisiontree](https://github.com/Health-Economics-in-R/CEdecisiontree) — lightweight cost-effectiveness analysis with decision trees
- [tristansnowsill/R-ENaBL](https://github.com/tristansnowsill/R-ENaBL) — R implementation of the ENaBL lung-cancer screening health economic model
- [Roche/Global-HTA-Evidence-Open](https://github.com/Roche/Global-HTA-Evidence-Open) — R packages supporting health technology assessment

**Epidemiology & public health**
- [EpiModel/EpiModel](https://github.com/EpiModel/EpiModel) — mathematical modelling of infectious disease dynamics
- [epinowcast/epinowcast](https://github.com/epinowcast/epinowcast) — Bayesian real-time infectious disease surveillance and nowcasting
- [ropensci/fingertipsR](https://github.com/ropensci/fingertipsR) — R interface to England's Fingertips public health data
- [CDCgov/EPHTrackR](https://github.com/CDCgov/EPHTrackR) — R interface to the CDC National Public Health Tracking Network API
- [msberends/AMR](https://github.com/msberends/AMR) — antimicrobial resistance data analysis with evidence-based methods
- [Public-Health-Scotland/phsmethods](https://github.com/Public-Health-Scotland/phsmethods) — standardised public health methods in R
- [appliedepi-archive/epirhandbook_data](https://github.com/appliedepi-archive/epirhandbook_data) — data for the *Epidemiology R Handbook*
- [lindbrook/cholera](https://github.com/lindbrook/cholera) — John Snow's 1854 cholera map as an R package (a classic)

**Health statistics & biostatistics**
- [ddsjoberg/gtsummary](https://github.com/ddsjoberg/gtsummary) — presentation-ready summary and analytic result tables
- [kaz-yos/tableone](https://github.com/kaz-yos/tableone) — "Table 1" for baseline characteristics, with survey and weighting support
- [easystats/easystats](https://github.com/easystats/easystats) — a unified framework of statistical packages
- [bcaffo/MathematicsBiostatisticsBootCamp2](https://github.com/bcaffo/MathematicsBiostatisticsBootCamp2) — mathematical biostatistics course code
- [muschellij2/biostatmethods](https://github.com/muschellij2/biostatmethods) — data and code for methods in biostatistics
- [tlverse/tlverse-handbook](https://github.com/tlverse/tlverse-handbook) — Targeted Learning causal data science handbook
- [keaven/gsDesign](https://github.com/keaven/gsDesign) — group sequential design for clinical trials

**NHANES & survey data analysis**
- [SilentSpringInstitute/RNHANES](https://github.com/SilentSpringInstitute/RNHANES) — importing and analysing CDC NHANES data
- [cjendres1/nhanes](https://github.com/cjendres1/nhanes) — `nhanesA`: browse and retrieve NHANES data
- [john-m-burleson/NHANES-R-Programming](https://github.com/john-m-burleson/NHANES-R-Programming) — NHANES analysis with R
- [jamesjiadazhan/dietaryindex](https://github.com/jamesjiadazhan/dietaryindex) — dietary indices for NHANES and other dietary assessments

**Systematic review & meta-analysis**
- [wviechtb/metafor](https://github.com/wviechtb/metafor) — the meta-analysis package used in `bcg-meta-analysis`
- [MathiasHarrer/Doing-Meta-Analysis-in-R](https://github.com/MathiasHarrer/Doing-Meta-Analysis-in-R) — code for *Doing Meta-Analysis with R: A Hands-On Guide*
- [guido-s/meta](https://github.com/guido-s/meta) — R package `meta` for binary and continuous outcomes
- [prisma-flowdiagram/PRISMA2020](https://github.com/prisma-flowdiagram/PRISMA2020) — PRISMA 2020 flow diagrams
- [nealhaddaway/citationchaser](https://github.com/nealhaddaway/citationchaser) — forward and backward citation chasing
- [elizagrames/litsearchr](https://github.com/elizagrames/litsearchr) — systematic-review search terms from keyword co-occurrence networks

**Foundations**
- [hadley/r4ds](https://github.com/hadley/r4ds) — *R for Data Science*
- [rstudio/rmarkdown](https://github.com/rstudio/rmarkdown) — dynamic documents for R

### Contact

- GitHub issues on any repository above are welcome.
- `renguangxi202@gmail.com`

---

## 中文

### 你好，我是 Antide

我是一名**预防医学**专业的大三本科生，正在用 R 语言边学边做——围绕**因果推断、卫生经济学、流行病学、卫生统计学与循证合成**，搭建小而完整、可复现的项目。这里的每一个项目都从真实公开数据（或 R 包自带的教学数据集）出发，全部用脚本化 R 代码实现，一条命令即可从头复现。

- **语言与工具：** R（主用）、Stata / SPSS 基础、Git 与 GitHub、Markdown
- **正在练习的方法：** 因果推断（目标试验模拟、倾向性评分加权、IPTW / AIPW、g-computation、E 值）、决策分析建模（Markov 模型、分区生存模型、成本效果分析、概率敏感性分析、信息价值、预算影响分析）、传染病动力学建模（SEIR 微分方程模型）、疾病负担测算（DALY、YLL/YLD、HALE、生命表）、复杂抽样分析（NHANES）、多因素回归建模、meta 分析与 meta 回归，以及 R 包开发（`markovcea`）
- **工作方式：** 每个仓库都配有 `run_all.R` 一键流程、自动化合理性检查、CSV 结果表、出版级图表，以及中英双语 README

### 代表项目

| 项目 | 研究问题 | 方法 | 主要结果 |
|---|---|---|---|
| **[ldct-lung-screening-cea](https://github.com/renguangxi202-glitch/ldct-lung-screening-cea)** | 每年一次低剂量 CT 肺癌筛查是否具有成本效果？ | 4 状态 Markov 模型、25 年时间跨度、3% 贴现、半周期校正、单因素/二维敏感性分析、2000 次 PSA、CEAC 与 EVPI、GAM 元模型 EVPPI、盈亏平衡价格、情景分析与 5 年预算影响分析 | 增量成本效果比 **约 82,400 美元/QALY**；10 万美元/QALY 阈值下具有成本效果的概率 **69.8%**；EVPI **301 美元/人**（人群 **1.42 亿美元**）；5 年净预算影响 **3,250 万美元** |
| **[nhanes-sleep-hypertension](https://github.com/renguangxi202-glitch/nhanes-sleep-hypertension)** | 美国成年人的睡眠时长与高血压是否相关？ | NHANES 2017–2018（n = 4,963）、复杂抽样设计（`svydesign`）、加权 Table 1、三步 `svyglm` logistic 模型、亚组分析 | 完全调整后**无统计学关联**（短睡眠 OR 0.93，95% CI 0.78–1.12；长睡眠 OR 1.03，0.84–1.26） |
| **[bcg-meta-analysis](https://github.com/renguangxi202-glitch/bcg-meta-analysis)** | 卡介苗接种能否预防结核病？纬度是否修饰其效果？ | 随机效应 meta 分析（REML + Knapp–Hartung）、预测区间、leave-one-out、meta 回归、亚组分析、Egger/Begg 检验、剪补法 | 合并 **RR 0.49（95% CI 0.33–0.73）**，I² = 92.2%；纬度解释了 **75.6%** 的异质性（每 10 度 RR 比值 0.75，p = 0.005） |
| **[nhefs-smoking-cessation-causal](https://github.com/renguangxi202-glitch/nhefs-smoking-cessation-causal)** | 吸烟者戒烟对 10 年体重变化的影响？ | NHEFS 目标试验模拟（n = 1,566）、7 种估计量（未校正、OLS、IPTW-HT、稳定/截尾 IPTW、g-computation、AIPW）、SMD 平衡与重叠诊断、1,000 次 bootstrap、IPCW 缺失敏感性、E 值、探索性亚组 AIPW | 校正后 10 年体重多增加 **3.45 kg**（AIPW；95% CI 2.58–4.49）；七种校正估计量稳定在 3.42–3.51 kg（未校正 2.54 kg）；最大 \|SMD\| 由 0.282 降至 0.037；E 值 2.35 |
| **[partitioned-survival-cea](https://github.com/renguangxi202-glitch/partitioned-survival-cea)** | 已切除 III 期结肠癌的辅助左旋咪唑 + 5-FU 治疗是否具有成本效果？ | 基于 NCCTG 试验个体数据的 3 状态分区生存模型、6 种参数生存分布（`flexsurv`）、AIC 选型、10 年外推、12 个确定性情景、8 参数单因素敏感性分析 | 基础情形 ICER **17,624 美元/QALY**（增量成本 13,255 美元，增量效果 **0.752** QALY）；10 万美元/QALY 阈值下 NMB **+61,953 美元**；12 个情景 ICER 13,502–18,762 美元（成本与效用为示意值） |
| **[seir-vaccination-sim](https://github.com/renguangxi202-glitch/seir-vaccination-sim)** | 阻断一场暴发需要多高的疫苗覆盖率？晚启动又要付出什么代价？ | 确定性 SEIR 微分方程模型（`deSolve`）、渗漏型疫苗、R₀ 1.5–4、覆盖率 × VE 网格（441 次模拟）、临界覆盖率、接种延迟 0–120 天 | R₀ = 2.5 时：第 86 天峰值 **16.2%**、最终规模 **89.3%**；VE 80% 时临界覆盖率 **75%**；70% 覆盖率 + VE 80% 仍出现缓慢流行（9.9%）；延迟 60 天使避免感染比例从 99.9% 降到 **64.5%** |
| **[daly-burden-analysis](https://github.com/renguangxi202-glitch/daly-burden-analysis)** | 人群损失了多少健康寿命？损失发生在哪里？ | 从零实现 Chiang 生命表与 YLL/YLD、贴现与年龄权重情景；WHO GHE 2000–2023 年 185 国面板（LE、HALE、缺口）；2023 年环境空气污染归因 DALY（WHO `AIR_7`） | 中国 LE 72.1 → 77.9、HALE 63.2 → 68.0、失能缺口 8.9 → **9.9 年**（185 国第 108 位）；跨国 r(LE, 缺口) = **0.87**；全球环境空气污染 **1.168 亿** DALY，中国 2,627 万（22.5%，第 2 位） |
| **[markovcea](https://github.com/renguangxi202-glitch/markovcea)** | 能否把 Markov 成本效果流程做成一个零依赖的小型 R 包？ | R 包（仅依赖基础 R）：`run_markov()`（半周期校正、贴现、时变转移矩阵）、`cea_table()`、`efficiency_frontier()`、`ceac()`、`evpi()`；107 条 testthat 断言；GitHub Actions 运行 R CMD check | 1.1.0 版（新增 getting-started vignette 与 [pkgdown 在线文档](https://renguangxi202-glitch.github.io/markovcea/)），107/107 测试通过；内置 1000 次 PSA 演示中，新药相对标准治疗 ICER **36,664 美元/QALY**，5 万美元/QALY 阈值下成本效果概率 55.2%，人均 EVPI 14,298 美元 |

| 因果推断 · 估计量对比 | 卫生经济学 · 成本效果可接受曲线 | 流行病学 · 加权患病率 | 循证合成 · 森林图 |
|:---:|:---:|:---:|:---:|
| [![估计量森林图](assets/nhefs_forest.png)](https://github.com/renguangxi202-glitch/nhefs-smoking-cessation-causal) | [![CEAC 与 EVPI](assets/ldct_ceac_evpi.png)](https://github.com/renguangxi202-glitch/ldct-lung-screening-cea) | [![按睡眠时长的加权患病率](assets/nhanes_prevalence.png)](https://github.com/renguangxi202-glitch/nhanes-sleep-hypertension) | [![BCG 试验森林图](assets/bcg_forest.png)](https://github.com/renguangxi202-glitch/bcg-meta-analysis) |

以上八个项目均为基于公开数据或 R 包自带数据的**作品集 / 学习项目**，用于练习端到端研究流程，不应视为临床或政策建议。

### 仓库组织方式

```
<项目>/
├── R/            # 编号脚本（01_…、02_…、…、run_all.R）—— 一条命令复现全部结果
├── outputs/
│   ├── tables/   # README 中出现的每一个数字，均以 CSV 存盘
│   └── figures/  # README 中使用的 220 dpi PNG 图
├── tests/        # check_*.R —— 对生成结果的自动化合理性检查
├── README.md     # 中英双语：方法、结果、局限性、参考文献
└── LICENSE       # MIT
```

```bash
git clone https://github.com/renguangxi202-glitch/<项目>.git
cd <项目>
Rscript R/run_all.R            # 复现全部表格与图
Rscript tests/check_*.R        # 合理性检查
```

### 我学习中参考的开源 R 生态

以下是一份活跃、维护良好的仓库阅读清单，它们影响了我在公共卫生与卫生经济学中写 R 的方式。

**卫生经济学与决策建模**
- [hesim-dev/hesim](https://github.com/hesim-dev/hesim) — 卫生经济学仿真建模与决策分析
- [n8thangreen/health_economics_R_packages](https://github.com/n8thangreen/health_economics_R_packages) — 卫生经济学 R 包精选清单
- [giabaio/survHE](https://github.com/giabaio/survHE) — 卫生经济学评价中的生存分析（频率派 + 贝叶斯）
- [hesim-dev/rcea](https://github.com/hesim-dev/rcea) — 用 R 做应用型成本效果分析的课程材料
- [Excel-R-tutorials/Markov-model-introduction](https://github.com/Excel-R-tutorials/Markov-model-introduction) — 面向 Excel 用户的 R 语言 Markov 模型入门
- [Health-Economics-in-R/QALY](https://github.com/Health-Economics-in-R/QALY) — 考虑贴现的成本与 QALY 计算
- [Health-Economics-in-R/CEdecisiontree](https://github.com/Health-Economics-in-R/CEdecisiontree) — 基于决策树的轻量成本效果分析
- [tristansnowsill/R-ENaBL](https://github.com/tristansnowsill/R-ENaBL) — 肺癌筛查卫生经济学模型 ENaBL 的 R 实现
- [Roche/Global-HTA-Evidence-Open](https://github.com/Roche/Global-HTA-Evidence-Open) — 支持卫生技术评估（HTA）的 R 包合集

**流行病学与公共卫生**
- [EpiModel/EpiModel](https://github.com/EpiModel/EpiModel) — 传染病动力学的数学建模
- [epinowcast/epinowcast](https://github.com/epinowcast/epinowcast) — 贝叶斯实时传染病监测与 nowcasting
- [ropensci/fingertipsR](https://github.com/ropensci/fingertipsR) — 英国 Fingertips 公共卫生数据接口
- [CDCgov/EPHTrackR](https://github.com/CDCgov/EPHTrackR) — 美国 CDC 国家公共卫生追踪网络 API 的 R 接口
- [msberends/AMR](https://github.com/msberends/AMR) — 基于循证方法的抗菌药物耐药数据分析
- [Public-Health-Scotland/phsmethods](https://github.com/Public-Health-Scotland/phsmethods) — 标准化的公共卫生分析方法
- [appliedepi-archive/epirhandbook_data](https://github.com/appliedepi-archive/epirhandbook_data) — 《Epidemiology R Handbook》配套数据
- [lindbrook/cholera](https://github.com/lindbrook/cholera) — 约翰·斯诺 1854 年霍乱地图（经典案例的 R 包实现）

**卫生统计与生物统计**
- [ddsjoberg/gtsummary](https://github.com/ddsjoberg/gtsummary) — 可直接发表的汇总表与结果表
- [kaz-yos/tableone](https://github.com/kaz-yos/tableone) — 基线特征 "Table 1"，支持复杂抽样与加权
- [easystats/easystats](https://github.com/easystats/easystats) — 统一的统计建模工具框架
- [bcaffo/MathematicsBiostatisticsBootCamp2](https://github.com/bcaffo/MathematicsBiostatisticsBootCamp2) — 数理生物统计课程代码
- [muschellij2/biostatmethods](https://github.com/muschellij2/biostatmethods) — 生物统计方法的数据与代码
- [tlverse/tlverse-handbook](https://github.com/tlverse/tlverse-handbook) — Targeted Learning 因果数据科学手册
- [keaven/gsDesign](https://github.com/keaven/gsDesign) — 临床试验成组序贯设计

**NHANES 与复杂抽样数据分析**
- [SilentSpringInstitute/RNHANES](https://github.com/SilentSpringInstitute/RNHANES) — 导入与分析 CDC NHANES 数据
- [cjendres1/nhanes](https://github.com/cjendres1/nhanes) — `nhanesA`：浏览与获取 NHANES 数据
- [john-m-burleson/NHANES-R-Programming](https://github.com/john-m-burleson/NHANES-R-Programming) — 用 R 分析 NHANES 数据
- [jamesjiadazhan/dietaryindex](https://github.com/jamesjiadazhan/dietaryindex) — 面向 NHANES 等膳食评估的膳食指数计算

**系统综述与 Meta 分析**
- [wviechtb/metafor](https://github.com/wviechtb/metafor) — `bcg-meta-analysis` 使用的 meta 分析包
- [MathiasHarrer/Doing-Meta-Analysis-in-R](https://github.com/MathiasHarrer/Doing-Meta-Analysis-in-R) — 《Doing Meta-Analysis with R: A Hands-On Guide》配套代码
- [guido-s/meta](https://github.com/guido-s/meta) — 二分类与连续型结局的 `meta` 包
- [prisma-flowdiagram/PRISMA2020](https://github.com/prisma-flowdiagram/PRISMA2020) — 绘制 PRISMA 2020 流程图
- [nealhaddaway/citationchaser](https://github.com/nealhaddaway/citationchaser) — 前向与后向引文追踪
- [elizagrames/litsearchr](https://github.com/elizagrames/litsearchr) — 基于关键词共现网络的系统检索式构建

**基础**
- [hadley/r4ds](https://github.com/hadley/r4ds) — 《R for Data Science》
- [rstudio/rmarkdown](https://github.com/rstudio/rmarkdown) — R 动态文档

### 联系方式

- 欢迎在以上任意仓库提 Issue。
- `renguangxi202@gmail.com`