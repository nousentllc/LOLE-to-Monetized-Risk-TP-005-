# LOLE to Monetized Risk: A Unified Reliability Framework for MISO

## Research guide

Reviewed 23 December 2026 · [Source revision 161d80992](https://github.com/nousentllc/LOLE-to-Monetized-Risk-TP-005-/tree/161d8099264d8bcc4a2eb0a118a9472631b6193d)

### Manuscript and publication

[LOLE to Monetized Risk · TP-005](LOLE%20to%20Monetized%20Risk.pdf) · [TeX](LOLE%20to%20Monetized%20Risk.tex). The [build receipt](docs/compilation-2026-12-13.json) documents the archived rendering.

### Findings and implications

Expected unserved energy adds the size of shortages to a frequency-based planning assessment. Applying a value per lost MWh puts the exposure in dollars.

### Verification and Lean coverage

The derivations and examples connect planning margins, network limits and flexibility. This repository contains no Lean proof files.

### Negative results and counterexamples

Equal loss-of-load frequencies can mask different shortage depths and durations.

### Open questions

Which resource or transmission choice changes first as the value of lost load varies?

### Versions and reproduction

Check the appendix units before comparing avoided outage dollars with the incremental cost of capacity. [Source inventory](docs/ARTIFACT_CATALOG.md)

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

## Report files

[White paper and appendices](LOLE%20to%20Monetized%20Risk.pdf) · [Editable source](LOLE%20to%20Monetized%20Risk.tex)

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
