# An Empirical Assessment of Africa's Post-Quantum Cryptography Readiness and Strategic Roadmap

> [!IMPORTANT]
> **Published Research Article (DOI: [10.13140/RG.2.2.34553.10087](https://doi.org/10.13140/RG.2.2.34553.10087))**  
> This research has been officially published. Readers, researchers and policymakers can access and cite the full published research article on **[ResearchGate](https://doi.org/10.13140/RG.2.2.34553.10087)** or **Google Scholar**.

[![DOI](https://img.shields.io/badge/DOI-10.13140%2FRG.2.2.34553.10087-blue)](https://doi.org/10.13140/RG.2.2.34553.10087)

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
An-Empirical-Assessment-of-Africa-s-Post-Quantum-Cryptography-Readiness-and-Strategic-Roadmap/
├── An Empirical Assessment of Africa's Post-Quantum Cryptography Readiness and Strategic Roadmap.pdf   # Final 30-page publication-ready PDF
├── README.md                                      # Research summary, findings and visualizations
├── LICENSE                                        # Repository license
├── data/
│   ├── africa_54_pqc_readiness_dataset.csv        # 54-country World Bank WDI/Findex + Couzens (2026) dataset
│   └── global_benchmarks_worldbank.csv            # 6 global/regional World Bank benchmarks
├── results/
│   ├── africa_54_analytical_dataset.csv           # Enriched analytical dataset with DCIRI scores and log transforms
│   ├── statistical_summary.json                   # Complete statistical test outputs (OLS, Kruskal-Wallis, concentration)
│   ├── spearman_rho_matrix.csv                    # Pairwise Spearman rank correlation matrix
│   ├── spearman_p_matrix.csv                      # Pairwise Spearman p-value matrix
│   └── table1..table5_*.csv                       # Reproducible empirical tables
└── figures/                                       # All 10 publication-grade 300 DPI Times New Roman figures
    ├── fig1_pqc_readiness_and_global_divide.png
    ├── fig2_subregional_disparities.png
    ├── fig3_spearman_correlation_matrix.png
    ├── fig4_strategic_quadrant_exposure_vs_pqc.png
    ├── fig5_effect_sizes_and_regression.png
    ├── fig6_tls_concentration_and_lorenz.png
    ├── fig7_strategic_leapfrogging_paradox.png
    ├── fig8_high_exposure_priority_states.png
    ├── fig9_global_pqc_timelines.png
    └── fig10_energy_broadband_regression_scatter.png
```

---

## Citation (APA 7th Edition)

```text
Borngreat-Mensah, P. (2026). An empirical assessment of Africa's post-quantum cryptography readiness and strategic roadmap. ResearchGate. https://doi.org/10.13140/RG.2.2.34553.10087
```

---

## References (APA 7th Edition)

- Ali, A. B., & Mugigayi, F. (2026). Cyber resilience in Africa's industrial IoT: An empirical assessment of infrastructure predictors of AI governance readiness. IEEE ISADES, 1-11. https://doi.org/10.1109/isades69945.2026.11608195
- American Hospital Association (AHA). (2024). Change Healthcare cyberattack updates and impact assessment. American Hospital Association. https://www.aha.org/
- Anthropic, Amazon Web Services, Apple, Cloudflare, Google, Microsoft, OpenAI, & Oracle. (2026). Joint industry statement supporting accelerated transition to NIST-standardized post-quantum cryptography. https://www.anthropic.com/
- Asiimwe, H. (2026). African digital sovereignty, cross-border cybercrime and the future of networked governance. IGI Global, 265-290. https://doi.org/10.4018/979-8-2600-0288-9.ch009
- Baradziej, S. (2026). Harvest Now, Decrypt Later as a cross-sector threat: A scoping review of data-confidentiality lifetimes against post-quantum migration readiness. International Journal of Computational Intelligence Systems. https://doi.org/10.1007/s44196-026-01526-2
- Besigomwe, K. (2025). Enhancing the Uganda Revenue Authority's financial auditing systems through quantum computing: Securing and verifying transactions in a post-quantum world. Zenodo. https://doi.org/10.5281/zenodo.18166266
- Center for Strategic and International Studies (CSIS). (2026). Significant cyber incidents: Salt Typhoon telecommunications espionage and autonomous AI offensive threats (2024-2026). CSIS. https://www.csis.org/programs/strategic-technologies-program/significant-cyber-incidents
- Chuma, K. G. (2026). Post-quantum cryptography for securing electronic health records in the South African public healthcare system. Journal of Information Systems and Informatics, 8(1), 1241-1263. https://doi.org/10.63158/journalisi.v8i1.1423
- Cloudflare. (2026). Project Quantum Leap: Cloudflare will be fully post-quantum in 2027. Cloudflare Blog. https://blog.cloudflare.com/project-quantum-leap
- Couzens, B. (2026). Africa's post-quantum readiness 2026: A 54-country empirical assessment. Zenodo. https://doi.org/10.5281/zenodo.21770200
- Dada, K. S. J. (2026). Quantum computing, blockchain technology and its future impact on library encryption standards in Nigerian libraries. Journal of Computer and Artificial Intelligence (JoCAI). https://talenta.usu.ac.id/JoCAI/article/view/24708
- Demir, E. D., Bilgin, B., & Onbasli, M. C. (2025). Performance analysis and industry deployment of post-quantum cryptography algorithms. arXiv. https://doi.org/10.48550/arxiv.2503.12952
- Erol, V. (2025). The strategic imperative of quantum readiness: A comprehensive review of post-quantum cryptography. Preprints. https://doi.org/10.20944/preprints202509.1720.v1
- European Commission. (2025). A coordinated implementation roadmap for the transition to post-quantum cryptography. NIS Cooperation Group, European Union. https://digital-strategy.ec.europa.eu/
- Ghayad, Y. (2026). Harvest Now, Decrypt Later: A time-dependent threat model and migration framework for post-quantum cryptography. Zenodo. https://doi.org/10.5281/zenodo.20261942
- Google. (2026). Advancing our transition to post-quantum cryptography across Google Cloud, Cloud KMS and Chrome. Google Security Blog. https://security.googleblog.com/
- GSMA. (2026). The state of the industry report on mobile money 2026. GSMA. https://www.gsma.com/sotir/
- Gullu, M., & Sogut, E. (2026). Post-quantum cryptography migration in communication networks: A systematic review of protocol integration, performance trade-offs and transition readiness. Electronics, 15(20), 4652. https://doi.org/10.3390/electronics15204652
- Harris, A., Goodman, S. E., & Traynor, P. (2013). Privacy and security concerns associated with mobile money applications in Africa. Washington Journal of Law, Technology & Arts, 8(3), 245-263.
- Hussain, M. A. (2024). Cybersecurity in the era of quantum computing: Preparing for post-quantum threats. Nanotechnology Perceptions, 616-629. https://doi.org/10.62441/nano-ntp.vi.3555
- IBM. (2026). IBM Quantum Safe: Three-wave post-quantum cryptography transition schedule and automated CBOM discovery. IBM Research. https://www.ibm.com/quantum/quantum-safe
- Idim, A. N. (2025). Development and implementation of a quantum-resistant cryptographic agility framework using CRYSTALS-Kyber and blockchain-based key exchange for financial infrastructure security. Asian Journal of Advanced Research and Reports, 19(7), 121-141. https://doi.org/10.9734/ajarr/2025/v19i71086
- International Telecommunication Union (ITU). (2024). Global Cybersecurity Index 2024 (5th ed.): Measuring commitment to cybersecurity. International Telecommunication Union. https://www.itu.int/en/ITU-D/Cybersecurity/Pages/global-cybersecurity-index.aspx
- INTERPOL. (2025). Africa cyberthreat assessment report 2025: Cybercrime trends, critical infrastructure targeting and Operation Serengeti. International Criminal Police Organization. https://www.interpol.int/
- Jena, J. (2025). The quantum security deadline: Building crypto-agility against Harvest Now, Decrypt Later threats. European Journal of Computer Science and Information Technology, 13(52), 35-52. https://doi.org/10.37745/ejcsit.2013/vol13n523552
- Jhessim, E., & Santigie-Sankoh, T. (2025). Quantum computing in financial security: A risk management framework for systemically important financial institutions. World Journal of Advanced Research and Reviews, 25(1), 1963-1967. https://doi.org/10.30574/wjarr.2025.25.1.0235
- Kuka, C., Muhyaddin, S., Teh, P. L., & Davies, L. (2026). Global roadmaps for post-quantum era in finance: Policies, timelines and a pragmatic playbook for migration. FinTech, 5(1), 16. https://doi.org/10.3390/fintech5010016
- Linwa, A. C. B., & Lebi, J.-M. D. (2020). Survey of cryptography algorithms for Sub-Saharan countries. International Journal of Computer Science and Network Security, 17(2), 1-23.
- Mamun, S. M. (2026). Epistemic shifts, energy demarcation and sovereign preparedness: A strategic leapfrogging framework for resource-constrained economies in the quantum era. Zenodo. https://doi.org/10.5281/zenodo.22990308
- Mansur, M. C. (2025). A quantum-safe, interoperable and decentralized payment infrastructure for the post-classical era as a strategic framework for secure global transactions. European Scientific Journal, 21(19), 17. https://doi.org/10.19044/esj.2025.v21n19p17
- Maruma, K. (2024). Harmonizing technology resources for intra-Africa trade: A digital transformation perspective. International Journal of Linguistics, Applied Psychology and Technology (IJLAPT), 1(6), 7-17. https://doi.org/10.69889/ijlapt.v1i06.68
- Microsoft. (2026). Accelerating post-quantum cryptography migration to 2029 under the Secure Future Initiative. Microsoft Security. https://www.microsoft.com/en-us/security/
- Muzenda, H., & Ndlovu, B. M. (2026). Post-quantum migration in the financial sector: A systematic review of readiness, risks and transition frameworks. Journal of Information Systems and Informatics, 8(2), 1368-1415. https://doi.org/10.63158/journalisi.v8i2.1477
- National Institute of Standards and Technology (NIST). (2026). NIST report provides guidelines for transition to post-quantum cryptography standards (NISTIR 8547). U.S. Department of Commerce. https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography
- National Security Agency (NSA). (2025). Commercial National Security Algorithm Suite 2.0 (CNSA 2.0) cybersecurity advisory and transition timelines. U.S. Department of Defense. https://www.nsa.gov/Cybersecurity/Post-Quantum-Cybersecurity-Resources/
- Ndayisabye, J. C. (2026). Securing tomorrow's secrets today: A post-quantum cryptography defense framework using CRYSTALS-Dilithium and CRYSTALS-Kyber for email security in resource-constrained institutions. Figshare. https://doi.org/10.6084/m9.figshare.32906735
- Neza, F., Joseph, A., & Joseph, M. (2022). E-money security dilemma: Advanced cybersecurity mechanisms and legacy mobile payments in Sub-Saharan Africa. IADIS International Conference on WWW/Internet. https://doi.org/10.33965/ac_icwi2022_202208l013
- Ngwenya, T., & Ndlovu, B. M. (2026). A systematic review of post-quantum cryptography for healthcare data protection: Performance, readiness and deployment challenges. Journal of Applied Informatics and Computing, 10(1), 134-149. https://doi.org/10.30871/jaic.v10i1.11836
- Nwakamma, S., et al. (2026). Crypto-agile migration to hybrid post-quantum cryptography in enterprise TLS, PKI, VPN and cloud-native systems and services. Global Journal of Computer Science, 2(2), 216. https://doi.org/10.51594/gjcs.v2i2.216
- Ott, D., & Peikert, C. (2019). Identifying research challenges in post-quantum cryptography migration and cryptographic agility. arXiv. https://arxiv.org/abs/1909.07353
- Pasupuleti, M. K. (2026a). Post-quantum cybersecurity and cryptographic governance for AI-era digital infrastructure. NESX Press. https://doi.org/10.62311/nesx/rb3jy-978-81-688729-7-4
- Pasupuleti, M. K. (2026b). Quantum-safe cyber-defence for financial infrastructure: A public policy evaluation framework for post-quantum cryptography and quantum communications. NESX Journal, 6(6), 130-169. https://doi.org/10.62311/nesx/rpj4-30062026
- Quantum-Safe Ethiopia. (2025). Quantum-safe Ethiopia: A strategic blueprint for post-quantum cryptography readiness. Zenodo. https://doi.org/10.5281/zenodo.16947071
- Samori, I., Odularu, G., Potter, L., & Palmer, X.-L. (2023). Biocybersecurity and deterrence: Hypothetical Rwandan considerations. Proceedings of the International Conference on Information Warfare and Security, 18(1), 348-354. https://doi.org/10.34190/iccws.18.1.1012
- Taki, K. (2026). Quantum risk and the governance gap: A threat-informed prioritization framework for critical infrastructure and space systems. Figshare. https://doi.org/10.1184/r1/33941119
- World Bank. (2026). World Development Indicators (WDI) and Global Findex Open Data API (v2): Access to electricity, internet users, secure Internet servers, mobile subscriptions, fixed broadband, GDP, population and financial account ownership. The World Bank Group. https://api.worldbank.org/v2/
