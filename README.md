# HIV Drug Resistance & Salvage Studio

**Live Workbench:** [https://adilk83.github.io/HIV_Drug_Resistance/](https://adilk83.github.io/HIV_Drug_Resistance/)

An interactive, offline-capable clinical decision-support and educational workbench for HIV-1 genotypic resistance interpretation, epistasis analysis, and salvage antiretroviral therapy (ART) regimen construction. Built as a zero-dependency, single-file web application (`index.html`) for bedside teaching, infectious diseases fellowship training, and academic case simulation.

---

## Core Modules

### 1. Genotype & Archive Lab
* **Longitudinal Timepoint Archiving:** Organizes mutations across 5 distinct clinical buckets (*Baseline / Historical*, *Prior Failure #1*, *Prior Failure #2*, *Current Plasma RNA*, and *Proviral DNA Archive*) and merges them into a **Cumulative Master Genotype** with a clonal emergence and reversion trajectory diff.
* **Smart Mutation Parser:** Supports batch entry and multi-timepoint prefixes (e.g., `PF1: K65R, M184V; RNA: IN:R263K`) across `PR`, `RT` (NRTI, NNRTI, and Connection/RNase H domains), `IN`, `CA` (Capsid), `GP120`, `GP41`, `GAG`, and `ISL`.
* **Official ASI2 XML Engine:** Ships with bundled offline ASI2 XML rule sets for **Stanford HIVdb (v10.2, 2026-04-26)**, **ANRS (v34 bundled; v36 supported)**, and **Rega (v10.0.0, May 2017)**, plus support for uploading, pasting, or auto-fetching custom ASI2 XML files.
* **Sample & Clinical Caveats:** Flags off-ART reversion kinetics (`>4 weeks` post-cessation), proviral DNA `APOBEC3G` G→A hypermutation artifacts (`M184I`, `M230I`), archived ibalizumab / gp120 V5-loop glycosylation loss, `HLA-B*5701` status, subtype nuances (`Subtype C`, `Subtype A6`, `CRF01_AE`, `HIV-2` guardrails), and viral load context.
* **Click-to-Cascade Inspector:** Interactive 3-algorithm breakdown and mechanistic cascade across 20 curated mutational clusters and individual resistance chips.

### 2. Multi-Algorithm & Epistasis Matrix
* **Side-by-Side 25-Drug Comparison:** Evaluates all major NRTIs, NRTTIs (`ISL`), NNRTIs (`DOR`, `ETR`, `RPV`, `EFV`, `NVP`), boosted PIs (`DRV`, `ATV`, `LPV`), INSTIs (`DTG`, `BIC`, `CAB`, `RAL`, `EVG`), and entry/capsid agents (`LEN`, `FTR`, `MVC`, `IBA`, `T20`) with explicit rule provenance and discordance highlighting.
* **Epistasis, Fitness & Hypersensitization Visualizer:** Surfaces antagonistic/hypersensitizing interactions (`M184V/I → TDF/TAF/ZDV`, `K65R → ZDV/ISL`, `I50L`, `L76V`) alongside compensatory and domain-epistasis pairs (`Q148 + G140`, `R263K`, `E138K + M184I`, `RT Connection N348I`, `Gag` cleavage sites, `Capsid Q67H + N74D/K70R`, `M184V + A114S`).
* **Phenotypic Fold-Change (FC) Sandbox:** Compares observed PhenoSense IC50 fold-changes against Lower/Upper Clinical Cutoffs (`LCC`/`UCC`) and biological cutoffs (`BCO`) to flag genotype–phenotype discordance.
* **Switch & Emerging Agent Context:** Evaluates eligibility and resistance barriers for **IDVYNSO (doravirine 100 mg / islatravir 0.25 mg)** and investigational **bictegravir/lenacapavir (BIC/LEN)**.

### 3. Salvage Regimen Builder & Guidance Engine
* **Guideline & Heuristic Activity Scoring:** Displays the **NIH/DHHS Virologic Failure** active-agent assessment alongside configurable weighting modes (*Literature-Grounded Potency-Weighted*, *Unweighted Standard GSS*, and *Custom Weights*) with automatic duplicate-NRTI deduplication.
* **Adult & Pediatric Weight-Band Dosing (`3–60 kg`):** Evaluates adult (`≥35 kg`) and WHO/DHHS/FDA pediatric weight bands—including neonatal week-band granularity (`<2 weeks`, `2–<4 weeks`, `≥4 weeks`), preterm postmenstrual age (`PMA <42 weeks`) blocks, and age-specific formulation splits (`TDF` powder vs. tablets, `FTC/TAF` `120/15 mg` vs. `200/25 mg`, `DRV/r` BID-only `<15 kg`, `PREZCOBIX PED`, `ATV/r` powder vs. capsules, `DTG` dispersible vs. film-coated).
* **Comorbidity & DDI Guardrails:** Real-time alerts and one-click regimen quick-fixes for TB rifamycins (`rifampicin` + 14-day induction washout tail vs. `rifabutin`), polyvalent cations, anticonvulsants, acid suppression, `ETR + DTG`, statins, DOACs, gender-affirming hormones/ethinyl estradiol, `HBsAg+` HBV co-infection, 2nd/3rd-trimester pregnancy, numeric `CrCl/eGFR` & chronic hemodialysis cutoffs, rifapentine (`3HP`/`1HP`), corticosteroids, transplant calcineurin inhibitors, and QT-prolonging antiarrhythmics.
* **Consult Note Export:** Generates a structured, plain-text EHR / ID consult summary with one-click clipboard copy and print/PDF styling.

### 4. Case Simulator (25 Clinical & Fellowship Scenarios)
* Covers first/second-line INSTI failures, `NADIA`/`DAWNING` NRTI recycling, `VIKING-3` `Q148` pathways, `R263K` and `G118R`, `N348I` connection-domain escape, `APOBEC3G` proviral traps, off-ART reversion, `CAPELLA` capsid `M66I` emergence, `CRF01_AE` `gp120` polymorphisms, pregnancy, `HBV` co-infection, `CKD Stage 4`, oral `2-1-1` / `CAB-LA` (`LEVI`) / `LEN-SC` PrEP breakthroughs, minority-variant NGS, post-rifampicin washout, and pediatric weight-band salvage.
* Includes **Challenge Mode** (automated regimen grading and mechanism-based pitfall critiques) and **Guided Walkthrough Mode**.

### 5. Bedside Reference & Guidelines
* Interactive **PrEP Breakthrough & 2-1-1 Decision Tree** (*Oral TDF/FTC & TAF/FTC*, *Injectable CAB-LA*, and *Injectable LEN-SC / YEZTUGO*).
* Interactive accordions for high-yield fellowship traps, assay triage (`Sanger`, `NGS`, `PhenoSense`, `Proviral DNA`, `Coreceptor Tropism`), low-level viremia (`LLV`) vs. virologic failure management, special population DDI tables, and HIV-2 / non-B subtype pearls.

---

## Deployment & Local Use

* **GitHub Pages:** Rename `hiv_salvage_studio.html` to `index.html` in the repository root and deploy from the `main` branch (`/` root) in **Settings → Pages**.
* **Offline / Local Browser:** Download `index.html` and open it directly in any modern desktop or mobile browser (Chrome, Safari, Firefox, Edge). No build step, server, or internet connection is required.
* **Privacy:** All genotype entries, clinical flags, and custom XMLs remain locally in the browser's `localStorage` and are never transmitted externally. A one-click **Erase all saved data from this browser** control is included in the **References** tab for shared workstations.

---

## Disclaimer

For clinical decision-support, academic reference, and educational simulation only. Always correlate outputs with official laboratory reports, full patient treatment histories, and current NIH/DHHS, WHO, or local HIV treatment guidelines.
