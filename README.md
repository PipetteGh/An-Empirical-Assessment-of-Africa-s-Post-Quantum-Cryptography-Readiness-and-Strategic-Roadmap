# An Empirical Assessment of Africa's Post-Quantum Cryptography Readiness and Strategic Roadmap

**Author:** Peter Borngreat-Mensah  
**Role:** Computer Scientist and Cybersecurity Researcher  
**Institution:** Department of Applied Cybersecurity, Kadir Has University - Turkiye  
**Format:** IEEE Research Article Structure | APA 7th Edition Referencing | Times New Roman 12pt  
**Keywords:** Africa post-quantum readiness, crypto-agility, Harvest Now Decrypt Later (HNDL), NIST FIPS 203/204/205, post-quantum cryptography (PQC), quantum-resistant security  

---

## Abstract

Rapid advances in quantum computing and autonomous artificial intelligence (AI) accelerated global post-quantum cryptography (PQC) migration deadlines to 2027-2029 across major technology companies including Amazon AWS, Apple, Cloudflare, Google, IBM, Meta and Microsoft. Across Sub-Saharan Africa, where mobile money systems processed $1.4 trillion in 2025 using legacy classical encryption, delayed transition risked retrospective decryption and global supply chain exclusion. This study conducted an empirical assessment of all 54 African sovereign states by integrating 54-country national PQC readiness records with live World Bank Open Data indicators and six global benchmarks, cross-validated against International Telecommunication Union (ITU) Global Cybersecurity Index 2024 tiers. Non-parametric tests, Spearman correlations, ordinary least squares (OLS) regression and Lorenz concentration analysis yielded four key findings. First, 85.2% (46 of 54) of African nations lacked publicly verifiable national PQC programs and zero states operated a comprehensive migration plan. Second, Sub-Saharan Africa averaged 903 secure Internet servers per million people versus 179,608 in North America, while South Africa alone held 87.65% of Africa's 1,216,430 secure servers (Gini = 0.950). Third, total secure server volume (p < 0.001, r = 0.804), total GDP (p < 0.001, r = 0.733) and electricity access (p = 0.007, r = 0.606) significantly distinguished PQC-active states, whereas GDP per capita (p = 0.335) did not, validating strategic leapfrogging by Ethiopia and Rwanda despite policy gaps in West Africa. Finally, the study formulated six evidence-based recommendations and a 2026-2035 roadmap.

---

## Overview

This repository hosts the complete peer-review-ready research manuscript, live real-world datasets, reproducible statistical analysis pipeline and all **10 publication-grade 300 DPI visualizations** for **An Empirical Assessment of Africa's Post-Quantum Cryptography Readiness and Strategic Roadmap**.

Rapid advances in quantum computing and autonomous artificial intelligence (AI) accelerated global post-quantum cryptography (PQC) migration deadlines to **2027-2029** across major technology companies including **Amazon AWS, Anthropic, Apple, Cloudflare, Google, IBM, Meta, Microsoft, OpenAI and Oracle**, reinforced by sovereign mandates such as **U.S. NSA CNSA 2.0 (2027-2033)** and the **European Union Coordinated PQC Roadmap (2026-2035)**. Using real-world data across all **54 United Nations-recognized African sovereign states**, this study quantifies Africa's readiness gap, identifies high-exposure priority states and provides six actionable, evidence-based recommendations for African governments, regulators and enterprises.

---

## Core Empirical Findings

### 1. Continental PQC Governance Vacuum
- **85.2% (46 of 54)** of African states show no publicly verifiable national PQC-specific migration activity (Couzens, 2026).
- **0% (0 of 54)** currently meet Tier 4 for a comprehensive, funded national PQC migration program.
- Only **8 African states (14.8%)** demonstrate verifiable PQC activity: **Ethiopia and Rwanda** (Tier 3 Regional Leaders), **Kenya and Tunisia** (Tier 2 Structured Policy/Research) and **South Africa, Egypt, Morocco and Cameroon** (Tier 1 Limited Credible Evidence).

### 2. The Global Cryptographic Infrastructure Divide (198.9x Gap)
- Based on live World Bank Open Data (Netcraft TLS/SSL Secure Internet Servers per 1 million people):
  - **North America:** `179,608`
  - **European Union:** `74,703`
  - **World Average:** `16,381`
  - **East Asia and Pacific:** `5,322`
  - **Middle East and North Africa:** `1,179`
  - **Sub-Saharan Africa:** `903` (18.1x below the world average, 82.7x below the EU and **198.9x below North America**; median across all 54 African nations is only `52.3` servers per 1 million people).

### 3. Extreme Concentration of Africa's TLS/SSL Infrastructure (Gini = 0.950)
- Africa has **1,216,430** deployed secure Internet servers in total.
- **South Africa alone hosts 1,066,247 servers (87.65% of the entire continent)** yet sits only at Tier 1 PQC readiness.
- The **top 5 nations** (South Africa, Nigeria, Kenya, Morocco and Seychelles) hold **94.59%** of Africa's secure servers (Lorenz Gini coefficient = **0.950**), while two of those top five hubs (**Nigeria** with 22,887 servers and **Seychelles** with 16,939 servers) sit at Tier 0.

### 4. Sub-Regional Disparities and ITU GCI 2024 Cross-Validation
| AU Sub-Region | Countries (N) | PQC-Active (%) | Median Electricity (%) | Median Internet (%) | Median Servers / 1M | Median DCIRI (0-100) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| North Africa | 6 | 3 (50.0%) | 100.0 | 77.4 | 254.0 | 64.5 |
| Southern Africa | 9 | 1 (11.1%) | 60.6 | 51.8 | 90.0 | 34.5 |
| West Africa | 16 | 0 (0.0%) | 56.4 | 38.1 | 38.9 | 30.5 |
| Central Africa | 9 | 1 (11.1%) | 55.5 | 46.3 | 25.2 | 29.3 |
| East Africa | 14 | 3 (21.4%) | 56.0 | 29.6 | 38.7 | 26.7 |

- **West Africa Cross-Validation:** Although West Africa processed **$498 billion** in mobile money transactions in 2025 (GSMA, 2026) and holds strong classical cybersecurity institutions under the **ITU Global Cybersecurity Index (GCI) 2024** (**Ghana** Tier 1 at ~99.27/100; **Benin and Togo** Tier 2; **Nigeria** Tier 3 at 82.40; **Cote d'Ivoire and Senegal** Tier 3), **0 of 16 states** have published a binding national PQC-specific transition roadmap.

### 5. Strategic Leapfrogging Paradox and OLS Infrastructure Modeling
- **Mann-Whitney U Tests (PQC-Active n = 8 vs. Non-Active n = 46):** Total secure servers (`U = 332.0`, `p < 0.001`, `r = 0.804`), total GDP (`U = 305.0`, `p < 0.001`, `r = 0.733`), total population (`U = 297.0`, `p = 0.005`, `r = 0.614`), electricity access (`U = 295.5`, `p = 0.007`, `r = 0.606`) and fixed broadband (`U = 290.0`, `p = 0.008`, `r = 0.576`) significantly differentiate PQC-active states.
- **Per-Capita Wealth Is Not a Barrier:** **GDP per capita (`p = 0.335`)** and **financial account ownership (`p = 0.725`)** do **not** predict PQC readiness. East Africa's lower-income pioneers (**Ethiopia**, $933 GDP/capita and **Rwanda**, $1,124 GDP/capita) lead the continent, empirically proving that software-first PQC leapfrogging is achievable on existing classical hardware.
- **OLS Structural Model:** Infrastructure and economic fundamentals explain **68.3%** of cross-national variance in TLS/PKI server density (`R^2 = 0.683`, Adjusted `R^2 = 0.655`, `F(4, 46) = 24.77`, `p < 0.001`), with **fixed broadband penetration** (`beta = 0.389`, `p = 0.0014`) as the strongest unique predictor.

---

## All 10 Empirical Visualizations (300 DPI)

### Fig. 1: Continental PQC Readiness Distribution and Global Cryptographic Divide
![Fig 1 - PQC Readiness and Global Divide](figures/fig1_pqc_readiness_and_global_divide.png)

### Fig. 2: Extreme TLS/SSL Server Concentration and Lorenz Curve (Gini = 0.950)
![Fig 2 - TLS Concentration and Lorenz Curve](figures/fig6_tls_concentration_and_lorenz.png)

### Fig. 3: Sub-Regional Infrastructure and Cryptographic Disparities Across AU Sub-Regions
![Fig 3 - Sub-Regional Disparities](figures/fig2_subregional_disparities.png)

### Fig. 4: Spearman Rank-Order Correlation Matrix Across 54 African States
![Fig 4 - Spearman Correlation Matrix](figures/fig3_spearman_correlation_matrix.png)

### Fig. 5: Mann-Whitney U Effect Sizes and OLS Predictors of TLS/PKI Server Density
![Fig 5 - Effect Sizes and OLS Regression](figures/fig5_effect_sizes_and_regression.png)

### Fig. 6: Empirical Proof of the Strategic Leapfrogging Paradox
![Fig 6 - Strategic Leapfrogging Paradox](figures/fig7_strategic_leapfrogging_paradox.png)

### Fig. 7: Strategic Quadrant Analysis (DCIRI vs. Total Deployed Secure Servers)
![Fig 7 - Strategic Quadrant Analysis](figures/fig4_strategic_quadrant_exposure_vs_pqc.png)

### Fig. 8: Top 10 High-Exposure, Zero-Readiness (Tier 0) African Priority States
![Fig 8 - High-Exposure Tier 0 Priority States](figures/fig8_high_exposure_priority_states.png)

### Fig. 9: Electricity Access and Fixed Broadband Regression Drivers of TLS/PKI Density
![Fig 9 - Infrastructure Regression Drivers](figures/fig10_energy_broadband_regression_scatter.png)

### Fig. 10: Global Technology Industry, Sovereign Regulatory and Proposed African PQC Timelines (2025-2035)
![Fig 10 - Global and African PQC Timelines](figures/fig9_global_pqc_timelines.png)

---

## Six Evidence-Based Recommendations (Summary of Section VI)

1. **Prioritize Five Continental Cryptographic Anchor Hubs:** Elevate **South Africa** (87.65% of Africa's TLS servers) from Tier 1 to Tier 4, formalize timelines in **Kenya and Morocco** and launch national PQC task forces in **Nigeria and Seychelles** to protect 94.59% of Africa's domestically hosted TLS endpoints.
2. **Issue an Emergency West African Central Bank and Telecom PQC Directive:** Mobilize ECOWAS regulators (CBN, Bank of Ghana and BCEAO) to mandate Cryptographic Bills of Materials (CBOMs) within 12 months and hybrid TLS 1.3 (`X25519MLKEM768`) across mobile money switches, USSD gateways and payment APIs by 2028.
3. **Scale the East African Software-First Leapfrogging Model:** Deploy NIST FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA) via software updates on existing classical servers across the 46 Tier 0 states, backed by shared regional Quantum-as-a-Service (QaaS) testing sandboxes.
4. **Pair Day-One Quantum-Ready Procurement Mandates with Energy and Broadband Resilience:** Require FIPS 203/204/205 upgradability on all newly procured routers, HSMs, banking cores and smart-grid controllers while backing national IXPs and PKI roots with hybrid-renewable power.
5. **Mandate Crypto-Agile Defense and Archival PQC Encryption for Healthcare and E-Government Portals:** Following documented attacks on South Africa's NHLS, Kenya's eCitizen and Nigeria's NBS, require PQC encryption-at-rest, zero-trust segmentation and automated certificate rotation for 30-50 year health and civil records.
6. **Institutionalize AfCFTA Cross-Border PQC Governance and Talent Pipelines:** Harmonize PQC compliance and mutual PKI recognition under the AfCFTA Digital Trade Protocol (aligned with 2030-2035 global deprecation milestones) and scale university PQC curricula and CERT-to-bank fellowships.

---

## Repository Structure

```text
AfricaPostQuantumResearch/
├── An Empirical Assessment of Africa's Post-Quantum Cryptography Readiness and Strategic Roadmap.pdf   # Final 29-page publication-ready PDF
├── An Empirical Assessment of Africa's Post-Quantum Cryptography Readiness and Strategic Roadmap.docx  # Final formatted Word manuscript (Times New Roman 12pt)
├── An_Empirical_Assessment_of_Africas_Post-Quantum_Cryptography_Readiness_and_Strategic_Roadmap.md     # Full Markdown manuscript
├── data/
│   ├── africa_54_pqc_readiness_dataset.csv        # 54-country World Bank WDI/Findex + Couzens (2026) dataset
│   └── global_benchmarks_worldbank.csv            # 6 global/regional World Bank benchmarks
├── results/
│   ├── africa_54_analytical_dataset.csv           # Enriched analytical dataset with DCIRI scores & log transforms
│   ├── statistical_summary.json                   # Complete statistical test outputs (OLS, Kruskal-Wallis, concentration)
│   ├── spearman_rho_matrix.csv                    # Pairwise Spearman rank correlation matrix
│   ├── spearman_p_matrix.csv                      # Pairwise Spearman p-value matrix
│   └── table1..table5_*.csv                       # Reproducible empirical tables
├── figures/                                       # All 8 publication-grade 300 DPI Times New Roman figures
├── scripts/
│   ├── analyze_africa_pqc.py                      # Core statistical analysis & Figs. 1, 3, 4, 7
│   ├── make_fig5.py                               # Effect size & OLS regression visualization (Fig. 5)
│   ├── make_extra_figures.py                      # Concentration/Lorenz, Leapfrogging & Priority States (Figs. 2, 6, 8)
│   └── build_research_article.py                  # Automated Markdown/DOCX builder & APA/style compliance auditor
└── .agents/skills/                                # Installed scientific research, statistical & publishing skills
```

---

## Reproducing the Analysis and Manuscript

Requires Python 3.11+ with `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `seaborn` and `python-docx`.

```bash
python scripts/analyze_africa_pqc.py
python scripts/make_fig5.py
python scripts/make_extra_figures.py
python scripts/build_research_article.py
```

---

## Citation (APA 7th Edition)

```text
Borngreat-Mensah, P. (2026). An empirical assessment of Africa's post-quantum cryptography readiness and strategic roadmap.
```
