# SWYNEX-Biological-Dataset-Analysis

## Comparative Sequence and Physicochemical Profiling of the Mammalian Oxytocin Receptor Across Contrasting Social Phenotypes

**Internship Program:** SWYNEX Technologies — Bioinformatics Internship  
**Intern:** Sampriti Roy | B.Sc. Biotechnology | Panskura Banamali College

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
- **Total Raw Dataset Size:** **6 multi-FASTA files** containing **23 total protein sequence records** downloaded directly from NCBI Protein searches.
- **Primary Analysis Dataset Size:** **6 canonical mammalian OXTR ortholog sequences** — one representative full-length sequence per target species, ranging from **388 to 391 amino acids** in length.

### Target Mammalian OXTR Orthologs — Primary Analysis Set

| S/N | Common Name | Scientific Name | Known Behavioral Trait Used for Selection | Selected RefSeq Accession ID | Sequence Length | Raw File Name and Isoform Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Human** | *Homo sapiens* | Highly social primate; reference benchmark | `NP_000907.2` | **389 aa** | `OXTR_Human.fasta` — Canonical isoform; identical sequence to isoforms `NP_001341582.1` through `NP_001341585.1` |
| 2 | **Chimpanzee** | *Pan troglodytes* | Close hominid relative with complex sociality | `XP_016795834.1` | **389 aa** | `OXTR_Chimpanzee.fasta` — Identical amino acid sequence to isoform `XP_063661372.1` |
| 3 | **House Mouse** | *Mus musculus* | Social and maternal rodent model organism | `NP_001074616.1` | **388 aa** | `OXTR_House Mouse.fasta` — Canonical isoform 1; identical sequence to isoform X1 `XP_036021816.1` |
| 4 | **Guinea Pig** | *Cavia porcellus* | Social caviomorph rodent model | `XP_013001788.1` | **390 aa** | `OXTR_Guinea Pig.fasta` — Isoform X2 matching canonical mammalian receptor length |
| 5 | **Leopard** | *Panthera pardus* | Predominantly solitary carnivore; behavioral contrast | `XP_019283838.2` | **388 aa** | `OXTR_Leopard.fasta` — Identical amino acid sequence to isoform `XP_019283837.2` |
| 6 | **Bottlenose Dolphin** | *Tursiops truncatus* | Marine mammal with high social intelligence | `XP_019800237.1` | **391 aa** | `OXTR_Dolphin.fasta` — Single full-length predicted RefSeq record |

### Raw Batch Records Filtered During Data Cleaning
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

### 2. Physicochemical Characterization via ExPASy ProtParam
All six cleaned sequences were analyzed using **ExPASy ProtParam** and summarized statistically in Microsoft Excel:

| Species | RefSeq Accession | Length | Molecular Weight Da | Theoretical pI | Asp and Glu Count | Arg and Lys Count | Instability Index | Stability Status | Aliphatic Index | GRAVY Score | Hydrophobic Residues Percent | Hydrophilic Residues Percent |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Human** — *Homo sapiens* | `NP_000907.2` | 389 aa | 42771.57 | 9.63 | 20 | 39 | 40.18 | Unstable | 109.67 | 0.520 | 52.70% | 47.30% |
| **Chimpanzee** — *Pan troglodytes* | `XP_016795834.1` | 389 aa | 42833.64 | 9.63 | 20 | 39 | 40.04 | Unstable | 109.15 | 0.524 | 52.70% | 47.30% |
| **House Mouse** — *Mus musculus* | `NP_001074616.1` | 388 aa | 42804.68 | 9.63 | 20 | 39 | 43.17 | Unstable | 110.39 | 0.533 | 51.80% | 48.20% |
| **Guinea Pig** — *Cavia porcellus* | `XP_013001788.1` | 390 aa | 43290.00 | 9.38 | 22 | 37 | 40.73 | Unstable | 107.33 | 0.473 | 51.80% | 48.20% |
| **Leopard** — *Panthera pardus* | `XP_019283838.2` | 388 aa | 42717.37 | 9.55 | 20 | 37 | 37.51 | Stable | 108.14 | 0.500 | 51.80% | 48.20% |
| **Bottlenose Dolphin** — *Tursiops truncatus* | `XP_019800237.1` | 391 aa | 43019.87 | 9.22 | 24 | 38 | 39.19 | Stable | 109.34 | 0.536 | 52.40% | 47.60% |
| **Mean Across 6 Species** | — | **389.17 aa** | **42906.19** | **9.51** | **21.00** | **38.17** | **40.14** | — | **109.00** | **0.514** | **52.20%** | **47.80%** |
| **Standard Deviation** | — | **1.17 aa** | **214.28** | **0.17** | **1.67** | **0.98** | **1.86** | — | **1.10** | **0.024** | **0.45%** | **0.45%** |

**Key Physicochemical Observations:**
- **Membrane-Bound Hydrophobicity:** All six orthologs show consistently positive GRAVY scores from **0.473 to 0.536** and a tightly conserved balance of **51.80% to 52.70% hydrophobic** versus **47.30% to 48.20% hydrophilic** amino acids, reflecting the seven hydrophobic transmembrane alpha-helices required for phospholipid bilayer integration as a Class A GPCR.
- **Basic Isoelectric Point:** Theoretical pI values remain tightly basic across all mammals from **9.22 to 9.63** due to an excess of positively charged Arg and Lys residues over negatively charged Asp and Glu residues, supporting electrostatic interactions at intracellular G-protein coupling loops.
- **High Thermal Stability:** Aliphatic index values range from **107.33 to 110.39**, indicating strong structural thermostability across diverse mammalian body temperatures.

### 3. Pairwise Sequence Homology Against Human OXTR via NCBI BLASTp
All six cleaned sequences were aligned against the Human OXTR reference sequence `NP_000907.2` using NCBI BLASTp:

| Subject Species | RefSeq Accession | Subject Length | Max Score | Query Cover | E-value | Percent Identity | Evolutionary Conservation Note |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Human** — *Homo sapiens* | `NP_000907.2` | 389 aa | 786 | 100% | 0.0 | 100.00% | Self-alignment baseline reference |
| **Chimpanzee** — *Pan troglodytes* | `XP_016795834.1` | 389 aa | 781 | 100% | 0.0 | 98.97% | Closest primate ortholog |
| **Leopard** — *Panthera pardus* | `XP_019283838.2` | 388 aa | 650 | 96% | 0.0 | 93.03% | Solitary carnivore ortholog |
| **House Mouse** — *Mus musculus* | `NP_001074616.1` | 388 aa | 659 | 96% | 0.0 | 91.96% | Social rodent model ortholog |
| **Bottlenose Dolphin** — *Tursiops truncatus* | `XP_019800237.1` | 391 aa | 693 | 100% | 0.0 | 91.03% | Social marine mammal ortholog |
| **Guinea Pig** — *Cavia porcellus* | `XP_013001788.1` | 390 aa | 674 | 96% | 0.0 | 89.04% | Caviomorph rodent ortholog |

**Key Homology Observations:**
- All mammalian orthologs achieved an **E-value of 0.0** and **Max Scores between 650 and 786**, confirming high evolutionary conservation of OXTR across mammalian orders.
- Query coverage is **100%** in primates and dolphin and **96%** in rodents and leopard, demonstrating in the NCBI BLASTp Graphical Summary that minor sequence variation is localized to the N-terminal extracellular tail while the core transmembrane and ligand-binding domains remain strongly conserved.

---

## Statistical Visualization and Scientific Interpretation

### 1. Multi-Chart Analytical Dashboard in Tableau Public and Microsoft Excel
To visually compare evolutionary conservation and membrane physicochemical stability across social and solitary mammals, an interactive multi-chart dashboard was developed in **Tableau Public** — `analysis/OXTR Dashboard.png` — alongside dynamic **Microsoft Excel** summary tables, `AVERAGEIF` group comparisons, `INDEX-MATCH` species lookup cards, Pivot Tables, and charts — `analysis/OXTR_Task3_Visualization.xlsx`:

<img src="analysis/OXTR%20Dashboard.png" alt="Comparative Sequence and Physicochemical Analysis of Oxytocin Receptor Dashboard" width="100%">

- **Visualization 1 — Membrane Residue Balance:** Stacked bar comparison of hydrophobic versus hydrophilic residue percentages across all six mammals, confirming a tightly preserved balance of **51.80% to 52.70% hydrophobic** versus **47.30% to 48.20% hydrophilic** amino acids.
- **Visualization 2 — Evolutionary Conservation:** Horizontal bar ranking of pairwise BLASTp sequence identity against Human OXTR differentiated by social behavior category, highlighting **98.97% identity** in Chimpanzee and **89.04% to 93.03% identity** across Leopard, House Mouse, Bottlenose Dolphin, and Guinea Pig.
- **Visualization 3 — Physicochemical Profile Scatter Plot:** Two-dimensional mapping of **Aliphatic Index** from **107.33 to 110.39** against **GRAVY Score** from **0.473 to 0.536** across taxonomic orders and social categories, illustrating positive hydropathicity and high thermostability across all mammalian lineages.

### 2. What These Visualizations DO Prove
- **Strong Evolutionary Conservation of Primary Sequence:** Mammalian OXTR maintains **89.04% to 100.00% sequence identity** with an **E-value of 0.0** across primates, rodents, cetaceans, and carnivores, with sequence divergence restricted mainly to the short N-terminal tail while the seven transmembrane helices and oxytocin-binding pocket remain conserved.
- **Conserved Membrane-Protein Physicochemical Architecture:** All six orthologs retain nearly identical hydrophobic enrichment near 52.20%, basic theoretical isoelectric points from 9.22 to 9.63, positive GRAVY scores, and high aliphatic indices, confirming evolutionary constraint to preserve lipid-bilayer insertion and receptor stability.

### 3. What These Visualizations DO NOT Prove
- **Coding Sequence Conservation Does Not Prove Identical Social Behavior:** High primary sequence similarity does not mean different mammalian species display identical social phenotypes. Notably, the predominantly solitary **Leopard** exhibits **93.03% sequence identity** with Human OXTR — higher than the highly social **Bottlenose Dolphin** at **91.03%** and **House Mouse** at **91.96%**.
- **Protein Sequence Metrics Do Not Measure Brain Expression or Gene Regulation:** Primary amino acid composition and pairwise homology cannot capture species-specific differences in brain receptor distribution, promoter DNA methylation, transcription factor binding, or neural circuit connectivity that govern social versus solitary behavior.

---

## Final Bioinformatics Report and Study Limitations

The complete formatted Word deliverable — **`report/SWYNEX_Final_Bioinformatics_Report_OXTR.docx`** — consolidates the full research question, materials and computational methods, statistical tables, embedded NCBI BLASTp Graphical Summary, Tableau Public dashboard, critical interpretation, study limitations, and references.

### Key Study Limitations
1. **Small Taxonomic Sample Size:** Evaluating six mammalian orthologs with a single solitary carnivore benchmark restricts statistical power for formal clade-wide hypothesis testing; expanding future datasets to 20 or more mammalian species would strengthen phylogenetic comparisons.
2. **Reliance on Predicted RefSeq Annotations:** While Human and House Mouse sequences represent experimentally curated `NP_` entries, the remaining four species rely on automated genome annotation models — `XP_` — which may contain minor N-terminal exon-boundary variations.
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
3. Sayers, E. W., et al. — 2024 — Database resources of the National Center for Biotechnology Information. *Nucleic Acids Research*, 52, D33–D43.
4. Gasteiger, E., et al. — 2005 — Protein Identification and Analysis Tools on the ExPASy Server. *The Proteomics Protocols Handbook*, 571–607.
5. Altschul, S. F., et al. — 1990 — Basic local alignment search tool. *Journal of Molecular Biology*, 215, 403–410.
6. Jurek, B., and Neumann, I. D. — 2018 — The oxytocin receptor: from intracellular signaling to behavior. *Physiological Reviews*, 98, 1805–1908.

---

## Author
**Sampriti Roy**  
B.Sc. Biotechnology
Bioinformatics Intern | SWYNEX Technologies
