# SWYNEX-Biological-Dataset-Analysis

## Comparative Sequence and Physicochemical Profiling of the Mammalian Oxytocin Receptor Across Contrasting Social Phenotypes

**Internship Program:** SWYNEX Technologies — Remote Bioinformatics Internship  
**Intern:** Sampriti Roy | B.Sc. Biotechnology, Panskura Banamali College

---

## Table of Contents
- **About the Project**
- **Research Question**
- **Why This Dataset Was Chosen**
- **Biological Dataset Selection and Provenance**
- **Data Cleaning, Physicochemical Profiling, and Homology Analysis**
- **Statistical Visualization and Scientific Interpretation**
- **Final Bioinformatics Report and Study Limitations**
- **Repository Structure**
- **Tools and Public Databases**
- **References**
- **Author**

---

## About the Project
The **Oxytocin Receptor**, encoded by the **OXTR** gene, is a Class A G-protein-coupled receptor expressed in the central nervous system and peripheral tissues. It mediates the neuroendocrine signaling of the hypothalamic nonapeptide hormone **oxytocin**, which regulates social recognition, pair-bonding, maternal care, emotional regulation, and stress response modulation.

This repository hosts the open-access mammalian **OXTR** protein sequence dataset retrieved from the National Center for Biotechnology Information, along with cleaned canonical FASTA sequences, physicochemical property summaries, pairwise sequence homology metrics, interactive Tableau Public and Microsoft Excel visual analytics, and the complete final bioinformatics report.

---

## Research Question
**How conserved are the primary amino acid sequence features and key physicochemical properties — including molecular weight, theoretical isoelectric point, instability index, aliphatic index, and hydrophobic versus hydrophilic amino acid composition — of the Oxytocin Receptor across mammalian species exhibiting contrasting social structures?**

---

## Why This Dataset Was Chosen
1. **Direct Molecular Bridge Between Hormones and Neuroscience:** OXTR translates endocrine oxytocin signals into neural circuit activity governing mammalian social bonding, maternal behavior, and stress buffering, making it an ideal target at the intersection of endocrinology and neurobiology.
2. **Purposeful Species Selection Based on Known Mammalian Behavior:** Rather than picking random organisms from NCBI, species selection was guided by well-established mammalian behavioral biology — comparing **highly social mammals** such as Human, Chimpanzee, and Bottlenose Dolphin, and **social rodent biomedical models** such as House Mouse and Guinea Pig, against a predominantly **solitary apex carnivore**, the Leopard. This comparative design enables systematic evaluation of conserved receptor regions alongside lineage-specific sequence variations.
3. **Open-Access Data Availability and Reproducibility:** Unlike restricted clinical phenotype cohorts in controlled-access repositories such as dbGaP that require formal institutional data-access requests, NCBI Protein RefSeq provides complete, curated, publicly downloadable FASTA sequences with zero access barriers.
4. **Appropriate Scale for In-Depth Sequence Analysis:** A six-species mammalian ortholog panel is broad enough to capture evolutionary divergence across primates, rodents, cetaceans, and carnivores while remaining focused enough for thorough residue-level inspection, physicochemical profiling, and comparative visualization.

---

## Biological Dataset Selection and Provenance

- **Primary Public Repository:** National Center for Biotechnology Information — NCBI Protein and RefSeq Databases
- **Repository Web Portal:** https://www.ncbi.nlm.nih.gov/protein/
- **File Format:** Standard Multi-FASTA amino acid sequence files with `.fasta` extension
- **Total Raw Input Dataset:** **6 multi-FASTA files** containing **23 total protein sequence records** downloaded directly from NCBI Protein searches.
- **Cleaned Output Dataset:** **6 canonical mammalian OXTR ortholog sequences** — one representative full-length sequence per target species, ranging from **388 to 391 amino acids** in length.

### Table 1 — Dataset Input-to-Output Cleaning Audit and Primary Ortholog Panel

| No. | Common Name | Scientific Name | Behavioral Ecology | Raw Input File | Raw Input Records | Filtered Out | Retained Output | Retained RefSeq ID | Length |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| 1 | **Human** | *Homo sapiens* | Highly social primate benchmark | `OXTR_Human.fasta` | 7 | 6 | 1 | `NP_000907.2` | **389 aa** |
| 2 | **Chimpanzee** | *Pan troglodytes* | Close hominid relative with complex sociality | `OXTR_Chimpanzee.fasta` | 3 | 2 | 1 | `XP_016795834.1` | **389 aa** |
| 3 | **House Mouse** | *Mus musculus* | Social and maternal rodent model | `OXTR_House Mouse.fasta` | 4 | 3 | 1 | `NP_001074616.1` | **388 aa** |
| 4 | **Guinea Pig** | *Cavia porcellus* | Social caviomorph rodent model | `OXTR_Guinea Pig.fasta` | 2 | 1 | 1 | `XP_013001788.1` | **390 aa** |
| 5 | **Leopard** | *Panthera pardus* | Predominantly solitary carnivore | `OXTR_Leopard.fasta` | 6 | 5 | 1 | `XP_019283838.2` | **388 aa** |
| 6 | **Bottlenose Dolphin** | *Tursiops truncatus* | Marine mammal with high social intelligence | `OXTR_Dolphin.fasta` | 1 | 0 | 1 | `XP_019800237.1` | **391 aa** |
| — | **Total Across 6 Species** | — | **5 Social and 1 Solitary Species** | **6 Multi-FASTA Files** | **23** | **17** | **6** | **6 Canonical ORFs** | **388–391 aa** |

### Breakdown of the 17 Filtered Raw Batch Records
Because NCBI Protein batch downloads include multiple predicted isoforms and related search hits, **17 redundant or non-target records** across the 6 raw FASTA files were cataloged and removed:

- **Redundant or Extended Isoforms — 8 records:** Human `NP_001341582.1`, `NP_001341583.1`, `NP_001341584.1`, and `NP_001341585.1` at 389 aa each; Chimpanzee `XP_063661372.1` at 389 aa; Mouse `XP_036021816.1` at 388 aa; Guinea Pig extended isoform X1 `XP_003464143.2` at 414 aa; and Leopard `XP_019283837.2` at 388 aa.
- **Truncated Partial Isoform — 1 record:** House Mouse OXTR isoform 2 `NP_001397175.1` at **75 aa**, lacking the N-terminal and transmembrane domains.
- **Non-Target Receptors and Neighboring Genes — 3 records:** Human melatonin receptor type 1B `NP_005950.1` at 362 aa, Human vasopressin V1a receptor `NP_000697.1` at 418 aa, and House Mouse inactive phospholipase C-like protein 2 `NP_038908.2` at 1128 aa.
- **Non-Target Species from Keyword Matches — 5 records:** Bonobo *Pan paniscus* `XP_054966873.1` at 389 aa, Clouded Leopard *Neofelis nebulosa* `XP_058582118.1` at 391 aa, Snow Leopard *Panthera uncia* `XP_049496864.1` at 390 aa, Leopard Cat *Prionailurus bengalensis* `XP_043443932.1` at 389 aa, and Northern Leopard Frog *Lithobates pipiens* `XP_077307700.1` at 384 aa.

---

## Data Cleaning, Physicochemical Profiling, and Homology Analysis

### 1. Sequence Quality Verification and Cleaning Workflow
- Filtered out all 17 redundant, truncated, and non-target records to retain one canonical full-length OXTR sequence per target species.
- Verified that all 6 retained sequences start with an initiator Methionine residue `M`, contain zero ambiguous or stop characters, and maintain uniform full-length open reading frames between 388 and 391 amino acids.
- Standardized all FASTA headers and compiled the cleaned dataset in `data/cleaned_fasta/OXTR_Cleaned_6Species.fasta`.

### 2. Table 2 — Physicochemical Characterization Outputs via ExPASy ProtParam and Microsoft Excel
Each cleaned amino acid sequence was evaluated using **ExPASy ProtParam** and summarized across all six species using dynamic descriptive statistics formulas in Microsoft Excel:

| Species | RefSeq ID | Length | Molecular Weight Da | Theoretical pI | Asp and Glu Count | Arg and Lys Count | Instability Index | Stability Status | Aliphatic Index | GRAVY Score | Hydrophobic Percent | Hydrophilic Percent |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Human** — *Homo sapiens* | `NP_000907.2` | 389 aa | 42771.57 | 9.63 | 20 | 39 | 40.18 | Unstable | 109.67 | 0.520 | 52.70% | 47.30% |
| **Chimpanzee** — *Pan troglodytes* | `XP_016795834.1` | 389 aa | 42833.64 | 9.63 | 20 | 39 | 40.04 | Unstable | 109.15 | 0.524 | 52.70% | 47.30% |
| **House Mouse** — *Mus musculus* | `NP_001074616.1` | 388 aa | 42804.68 | 9.63 | 20 | 39 | 43.17 | Unstable | 110.39 | 0.533 | 51.80% | 48.20% |
| **Guinea Pig** — *Cavia porcellus* | `XP_013001788.1` | 390 aa | 43290.00 | 9.38 | 22 | 37 | 40.73 | Unstable | 107.33 | 0.473 | 51.80% | 48.20% |
| **Leopard** — *Panthera pardus* | `XP_019283838.2` | 388 aa | 42717.37 | 9.55 | 20 | 37 | 37.51 | Stable | 108.14 | 0.500 | 51.80% | 48.20% |
| **Bottlenose Dolphin** — *Tursiops truncatus* | `XP_019800237.1` | 391 aa | 43019.87 | 9.22 | 24 | 38 | 39.19 | Stable | 109.34 | 0.536 | 52.40% | 47.60% |
| **Mean Across 6 Species** | — | **389.17 aa** | **42906.19** | **9.51** | **21.00** | **38.17** | **40.14** | — | **109.00** | **0.514** | **52.20%** | **47.80%** |
| **Standard Deviation** | — | **1.17 aa** | **214.28** | **0.17** | **1.67** | **0.98** | **1.86** | — | **1.10** | **0.024** | **0.45%** | **0.45%** |
| **Minimum** | — | **388.00 aa** | **42717.37** | **9.22** | **20.00** | **37.00** | **37.51** | — | **107.33** | **0.473** | **51.80%** | **47.30%** |
| **Maximum** | — | **391.00 aa** | **43290.00** | **9.63** | **24.00** | **39.00** | **43.17** | — | **110.39** | **0.536** | **52.70%** | **48.20%** |

**Key Physicochemical Observations:**
- **Membrane-Bound Hydrophobicity:** All six orthologs show consistently positive GRAVY scores from **0.473 to 0.536** and a tightly conserved balance of **51.80% to 52.70% hydrophobic** versus **47.30% to 48.20% hydrophilic** amino acids, reflecting the seven hydrophobic transmembrane alpha-helices required for phospholipid bilayer integration as a Class A GPCR.
- **Basic Isoelectric Point:** Theoretical pI values remain tightly basic across all mammals from **9.22 to 9.63** due to an excess of positively charged Arg and Lys residues over negatively charged Asp and Glu residues, supporting electrostatic interactions at intracellular G-protein coupling loops.
- **Thermal and Membrane Stability:** Aliphatic index values range from **107.33 to 110.39**, confirming strong structural thermostability across mammalian body temperatures. While Instability Index values cluster near the 40.0 heuristic threshold — classifying Leopard at 37.51 and Bottlenose Dolphin at 39.19 as in-vitro Stable and primate and rodent orthologs from 40.04 to 43.17 as borderline Unstable — ExPASy ProtParam's instability formula was calibrated primarily on soluble cytoplasmic proteins rather than integral membrane GPCRs stabilized inside lipid bilayers.

### 3. Table 3 — Social Versus Solitary Group Comparison via Excel AVERAGEIF
Grouping the cleaned orthologs by behavioral category using `COUNTIF` and `AVERAGEIF` in Microsoft Excel compares mean biophysical and sequence conservation outputs across social and solitary lineages:

| Social Category | Species Count | Mean Length | Mean Molecular Weight Da | Mean Theoretical pI | Mean Instability Index | Mean Aliphatic Index | Mean GRAVY Score | Mean Hydrophobic Percent | Mean BLASTp Identity |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Social Mammals** | 5 | 389.40 aa | 42944.01 | 9.50 | 40.66 | 109.18 | 0.517 | 52.28% | 94.20% |
| **Solitary Mammal** | 1 | 388.00 aa | 42717.37 | 9.55 | 37.51 | 108.14 | 0.500 | 51.80% | 93.03% |

*Note: Because the solitary category comprises a single carnivore benchmark — Leopard — these group values serve as descriptive comparative baselines rather than inferential statistical hypothesis tests.*

### 4. Table 4 — Pairwise Sequence Homology Outputs via NCBI BLASTp
All six cleaned sequences were aligned against the Human OXTR reference sequence `NP_000907.2` using NCBI BLASTp — Search RID `FKZAST7V114` — and ranked by descending Max Score to match the Graphical Summary alignment bars:

| Subject Species | RefSeq Accession | Subject Length | Max Score | Query Cover | E-value | Percent Identity | Conservation Tier and Domain Note |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Human** — *Homo sapiens* | `NP_000907.2` | 389 aa | 786 | 100% | 0.0 | 100.00% | Very High — Self-alignment reference benchmark |
| **Chimpanzee** — *Pan troglodytes* | `XP_016795834.1` | 389 aa | 781 | 100% | 0.0 | 98.97% | Very High — Full-length primate conservation |
| **Bottlenose Dolphin** — *Tursiops truncatus* | `XP_019800237.1` | 391 aa | 693 | 100% | 0.0 | 91.03% | High — Full-length cetacean alignment |
| **Guinea Pig** — *Cavia porcellus* | `XP_013001788.1` | 390 aa | 674 | 96% | 0.0 | 89.04% | Moderate — C-terminal cytoplasmic tail truncation |
| **House Mouse** — *Mus musculus* | `NP_001074616.1` | 388 aa | 659 | 96% | 0.0 | 91.96% | High — C-terminal cytoplasmic tail truncation |
| **Leopard** — *Panthera pardus* | `XP_019283838.2` | 388 aa | 650 | 96% | 0.0 | 93.03% | High — C-terminal cytoplasmic tail truncation |
| **Mean Across 6 Species** | — | **389.17 aa** | **707.17** | **98.00%** | **0.0** | **94.01%** | **All alignments exceed Max Score 650** |
| **Standard Deviation** | — | **1.17 aa** | **60.92** | **2.19%** | **0.0** | **4.45%** | **Consistent E-value of 0.0 across orders** |

**Key Homology Observations:**
- All mammalian orthologs achieved an **E-value of 0.0** and **Max Scores between 650 and 786**, confirming strong evolutionary conservation of OXTR across mammalian orders.
- In the **NCBI BLASTp Graphical Summary**, all six red alignment bars begin flush at **residue 1 — the N-terminus**. Human, Chimpanzee, and Bottlenose Dolphin span **100%** of the query sequence, whereas Guinea Pig, House Mouse, and Leopard terminate ~15 residues early on the right edge at **96% query cover** due to low-complexity Serine-rich motif masking in the extreme **C-terminal cytoplasmic tail — residues 375 to 389** — while the seven transmembrane helices and oxytocin-binding pocket align continuously.

---

## Statistical Visualization and Scientific Interpretation

### 1. Multi-Chart Analytical Dashboard in Tableau Public and Microsoft Excel
To visually compare evolutionary conservation and membrane physicochemical stability across social and solitary mammals, an interactive multi-chart dashboard was developed in **Tableau Public** — `analysis/OXTR Dashboard.png` — alongside dynamic **Microsoft Excel** summary tables, `AVERAGEIF` group comparisons, `INDEX-MATCH` species lookup cards, Pivot Tables, and charts — `analysis/OXTR_Task3_Visualization.xlsx`:

<img src="analysis/OXTR%20Dashboard.png" alt="Comparative Sequence and Physicochemical Analysis of Oxytocin Receptor Dashboard" width="100%">

- **Visualization 1 — Membrane Residue Balance:** Stacked bar comparison of hydrophobic versus hydrophilic residue percentages across all six mammals, confirming a tightly preserved balance of **51.80% to 52.70% hydrophobic** versus **47.30% to 48.20% hydrophilic** amino acids.
- **Visualization 2 — Evolutionary Conservation:** Horizontal bar ranking of pairwise BLASTp sequence identity against Human OXTR differentiated by social behavior category, highlighting **98.97% identity** in Chimpanzee and **89.04% to 93.03% identity** across Leopard, House Mouse, Bottlenose Dolphin, and Guinea Pig.
- **Visualization 3 — Physicochemical Profile Scatter Plot:** Two-dimensional mapping of **Aliphatic Index** from **107.33 to 110.39** against **GRAVY Score** from **0.473 to 0.536** across taxonomic orders and social categories, illustrating positive hydropathicity and high thermostability across all mammalian lineages.

### 2. Table 5 — Critical Scientific Interpretation of Visual Outputs

| What the Data and Visualizations DO Prove | What the Data and Visualizations DO NOT Prove |
| :--- | :--- |
| **1. Strong Coding-Sequence Conservation:** Mammalian OXTR preserves **89.04% to 100.00% amino acid identity** with an **E-value of 0.0** across primates, rodents, carnivores, and cetaceans, with alignment truncation restricted to the extreme C-terminal cytoplasmic tail while the seven transmembrane helices and ligand-binding core remain conserved. | **1. Sequence Conservation Does Not Prove Identical Social Behavior:** High OXTR protein identity does not mean mammalian species display identical social phenotypes. Notably, the predominantly solitary **Leopard** shares **93.03% sequence identity** with Human OXTR — exceeding both the highly social **Bottlenose Dolphin** at **91.03%** and **House Mouse** at **91.96%**. |
| **2. Uniform Membrane-Protein Architecture:** All six orthologs maintain a stable **~52.20% hydrophobic versus ~47.80% hydrophilic** residue ratio, basic theoretical pI from **9.22 to 9.63**, positive GRAVY scores, and high aliphatic indices, confirming strong purifying selection to preserve phospholipid bilayer integration and receptor stability. | **2. Sequence Metrics Do Not Measure Brain Expression or Epigenetics:** Primary amino acid sequence and physicochemical profiling cannot capture species-specific differences in forebrain receptor density, promoter DNA methylation, transcription factor regulation, or downstream neural circuit connectivity that govern social versus solitary behavior. |

---

## Final Bioinformatics Report and Study Limitations

The complete formatted Word deliverable — **`report/SWYNEX_Final_Bioinformatics_Report_OXTR.docx`** — consolidates the full research question, materials and computational methods, statistical tables, embedded NCBI BLASTp Graphical Summary, Tableau Public dashboard, critical interpretation, study limitations, and references.

### Key Study Limitations
1. **Small Taxonomic Sample Size:** Evaluating six mammalian orthologs with a single solitary carnivore benchmark restricts statistical power for formal clade-wide hypothesis testing; expanding future datasets to 20 or more mammalian species would strengthen phylogenetic comparisons.
2. **Reliance on Predicted RefSeq Annotations:** While Human and House Mouse sequences represent experimentally curated `NP_` entries, the remaining four species rely on automated genome annotation models — `XP_` — which may contain minor terminal exon-boundary variations.
3. **Absence of Non-Coding Regulatory and Transcriptomic Data:** Species-specific social behavior depends heavily on cis-regulatory promoter variation, CpG island methylation, and forebrain receptor expression levels rather than coding sequence differences alone.

---

## Repository Structure
```text
SWYNEX-Biological-Dataset-Analysis/
├── data/
│   ├── raw_fasta/
│   │   ├── OXTR_Chimpanzee.fasta
│   │   ├── OXTR_Dolphin.fasta
│   │   ├── OXTR_Guinea Pig.fasta
│   │   ├── OXTR_House Mouse.fasta
│   │   ├── OXTR_Human.fasta
│   │   └── OXTR_Leopard.fasta
│   └── cleaned_fasta/
│       └── OXTR_Cleaned_6Species.fasta
├── analysis/
│   ├── OXTR_Task2_Cleaning & Summery.xlsx
│   ├── OXTR_Task3_Visualization.xlsx
│   └── OXTR Dashboard.png
├── report/
│   └── SWYNEX_Final_Bioinformatics_Report_OXTR.docx
└── README.md
```

---

## Tools and Public Databases
- **Public Sequence Databases:** NCBI Gene and NCBI Protein RefSeq — https://www.ncbi.nlm.nih.gov/
- **Sequence Similarity and Homology Search:** NCBI BLASTp — https://blast.ncbi.nlm.nih.gov/
- **Physicochemical and Amino Acid Composition Analysis:** ExPASy ProtParam — https://web.expasy.org/protparam/
- **Statistical Summary and Data Modeling:** Microsoft Excel — Descriptive Statistics, `AVERAGEIF`, `INDEX-MATCH`, Pivot Tables, and Charts
- **Interactive Data Visualization:** Tableau Public
- **Final Report Documentation:** Microsoft Word

---

## References
1. Gimpl, G., and Fahrenholz, F. — 2001 — The oxytocin receptor system: structure, function, and regulation. *Physiological Reviews*, 81, 629–683.
2. Donaldson, Z. R., and Young, L. J. — 2008 — Oxytocin, vasopressin, and the neurogenetics of sociality. *Science*, 322, 900–904.
3. Jurek, B., and Neumann, I. D. — 2018 — The oxytocin receptor: from intracellular signaling to behavior. *Physiological Reviews*, 98, 1805–1908.
4. Sayers, E. W., et al. — 2024 — Database resources of the National Center for Biotechnology Information. *Nucleic Acids Research*, 52, D33–D43.
5. Gasteiger, E., et al. — 2005 — Protein Identification and Analysis Tools on the ExPASy Server. *The Proteomics Protocols Handbook*, 571–607.
6. Altschul, S. F., et al. — 1990 — Basic local alignment search tool. *Journal of Molecular Biology*, 215, 403–410.

---

## Author
**Sampriti Roy**  
B.Sc. Biotechnology — Final Year, Panskura Banamali College  
Bioinformatics Intern, SWYNEX Technologies
