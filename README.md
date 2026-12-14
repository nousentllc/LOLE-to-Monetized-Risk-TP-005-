# LOLE to Monetized Risk: A Unified Reliability Framework for MISO

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

Compiled from the unchanged public TeX: [PDF](<LOLE to Monetized Risk.pdf>). [Compilation receipt](docs/compilation-2026-12-13.json). This is an archived rendering of the source, with no new scientific or journal-readiness claim.


**Authors:** Justin Candler & Uriel (Nous Enterprises LLC)  
**Date:** August 2025  
**Framework:** Unified Energy Valuation Framework (UEVF)

## 📖 Overview

This repository contains the technical documentation, policy analysis, and mathematical models for **"LOLE to Monetized Risk,"** a dissertation-level framework designed to modernize Resource Adequacy (RA) planning in the Midcontinent Independent System Operator (MISO) region.

As the grid transitions toward high-renewable penetration and faces increasing extreme weather volatility, traditional binary metrics (like the 1-in-10 year LOLE standard) are insufficient. This project proposes shifting from **Loss of Load Expectation (LOLE)** to **Monetized Risk**, utilizing **Expected Unserved Energy (EUE)** priced at the **Value of Lost Load (VOLL)**.

## 🚀 Key Objectives

1.  **Monetize Reliability:** Transition planning targets from physical probabilities (days/year) to economic value ($/MWh), aligning investment incentives with societal value.
2.  **Operationalize UEVF:** Deploy the *Unified Energy Valuation Framework* to score interconnection queue projects based on their specific contribution to reducing system risk (Marginal Reliability Value).
3.  **Enhance Flexibility:** Specific protocols for integrating storage, hybrids, and Demand Response (DR) into MISO’s seasonal construct.
4.  **Queue Reform:** Introduce an "Accelerated Resource Adequacy Queue" (ARQ) to fast-track projects with high reliability value.

## 📂 Repository Contents

* **`LOLE_to_Monetized_Risk.pdf`**: The primary whitepaper detailing the policy framework, economic justifications, and implementation roadmap.
* **`UEVF_Metrics_Crosswalk`**: (Planned) Data schema mapping traditional MISO BPM standards to UEVF economic metrics.
* **`Appendices/`**:
    * *Appendix A:* Metric Derivations and Formulas (ASCDE, LMRV).
    * *Appendix B:* Compliance Overlays for MISO Business Practice Manuals (BPM-011, BPM-020).
    * *Appendix C:* Analytical details for Queue prioritization.

## 🛠️ Core Methodologies

### 1. The Reliability Valuation Equation
We define the **Adjusted System Cost of Delivered Electricity (ASCDE)** reliability adder as:

$$\text{Reliability Cost} = \sum_{h=1}^{8760} \frac{EUE_h \times VOLL_h}{Load_h}$$

### 2. Strategic Interventions
* **Transmission:** Valuation of transfer capacity based on "survival value" during Dunkelflaute events rather than just production cost savings.
* **Markets:** Implementation of scarcity pricing curves (ORDC) that reflect the true VOLL during emergency events.

## 🔗 Related Works
* *Ensuring MISO Resource Adequacy (2025–2043)*
* *Integrating Transmission-Constrained Deliverability into ELCC*
* *MISO BPM-011 (Resource Adequacy) Compliance Review*


## Citations

If you use this framework or code in your research, please cite the original whitepaper:

Bibtex

@techreport{candler2025lole,
  author      = {Candler, Justin and Uriel},
  title       = {LOLE to Monetized Risk: A Comprehensive Policy and Planning Framework for MISO's Reliability Future},
  institution = {Nous Enterprises LLC},
  number      = {ID-TP-005},
  year        = {2025},
  month       = {August},
  type        = {White Paper}
}

Candler, J., & Uriel. (2025). LOLE to Monetized Risk: A Comprehensive Policy and Planning Framework for MISO's Reliability Future (Technical Report No. ID-TP-005). Nous Enterprises LLC.

## 📜 License
This project is developed by Nous Enterprises LLC. Content is available for educational and planning review. Please cite the original authors when referencing this framework.

---
*For questions or collaboration regarding the UEVF implementation, please open an issue or contact the repository maintainers.*
