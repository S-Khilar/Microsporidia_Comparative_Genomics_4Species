# Comparative Genomics of Four Microsporidia Species



A comparative genomics and proteomics study of four Microsporidia species, integrating protein sequence similarity, functional annotation, orthogroup analysis, and targeted small-subunit (SSU) ribosomal protein investigation.



## Project Overview



This project investigates conserved and species-associated protein features across four Microsporidia species:



1. *Nosema bombycis* CQ1

2. *Nosema granulosis*

3. *Vairimorpha ceranae*

4. *Encephalitozoon intestinalis*



The workflow combines BLASTp, DIAMOND, Pfam/HMMER, MAFFT, and OrthoFinder with Python-based analysis and visualization.



The project also includes a targeted investigation of SSU-associated ribosomal protein families and a separate PTP2 sequence analysis.



## Genome and Proteome Overview



| Species | Predicted proteins |

|---|---:|

| *Nosema bombycis* CQ1 | 4,468 |

| *Nosema granulosis* | 3,639 |

| *Vairimorpha ceranae* | 2,288 |

| *Encephalitozoon intestinalis* | 1,938 |

| **Total** | **12,333** |



The *Nosema bombycis* CQ1 genome assembly used in this study is GCA_000383075.1.



The genome assemblies used in this study were obtained from NCBI:

| Species | Assembly accession |
|---|---|
| *Nosema bombycis* CQ1 | `GCA_000383075.1` |
| *Nosema granulosis* | `GCA_015832245.1` |
| *Vairimorpha ceranae* | `GCA_004919615.1` |
| *Encephalitozoon intestinalis* | `GCF_000146465.1` |



## Research Workflow



### 1. Data Preparation and Quality Assessment



- Collected genome and predicted protein sequence datasets.

- Organized protein FASTA and genome annotation files for four species.

- Performed sequence and dataset validation.

- Calculated genome and protein-related statistics.



### 2. Comparative Protein Sequence Analysis



BLASTp was used to compare the *Nosema bombycis* CQ1 reference proteome against the other three species.



The analysis included:



- Percentage sequence identity

- Query and subject coverage

- Bit score

- E-value

- Average identity

- Minimum identity



Candidate proteins were grouped into identity ranges:



- 76–100%

- 51–75%

- 26–50%

- 1–25%



Cross-species candidate selection focused on proteins with corresponding hits across all three comparison species.



### 3. Conserved Protein Identification



Candidate protein sets were assembled from the comparative sequence analysis.



Protein sequences were extracted from the four proteomes and organized for subsequent functional investigation.



### 4. Functional Annotation



DIAMOND was used for protein similarity searches against a UniProt-derived reference database.



Functional annotation fields included:



- Protein names

- Gene names

- Gene Ontology (GO) identifiers

- Enzyme Commission (EC) numbers



**Reported results:**



- Original candidate proteins: 279

- Final master annotation table: 279 rows

- Proteins with DIAMOND best-hit annotations: 219



The remaining candidates were retained in the master table even when suitable DIAMOND annotations were unavailable.



### 5. Orthogroup Analysis



OrthoFinder was used to investigate orthogroups across the four species.



**Summary:**



| Measurement | Result |

|---|---:|

| Total orthogroups | 2,221 |

| Orthogroups shared by all four species | 1,245 |



Species-specific orthogroups:



| Species | Species-specific orthogroups |

|---|---:|

| *Encephalitozoon intestinalis* | 8 |

| *Nosema bombycis* CQ1 | 174 |

| *Nosema granulosis* | 91 |

| *Vairimorpha ceranae* | 79 |



The analysis provides a comparative view of shared and species-associated protein groups.



### 6. Targeted SSU Ribosomal Protein Analysis



A Pfam/HMMER-based approach was used to investigate candidate cytosolic small-subunit-associated ribosomal protein families.



The workflow included:



1. Selection of candidate Pfam profiles.

2. Extraction of selected profiles using `hmmfetch`.

3. HMM database preparation using `hmmpress`.

4. Proteome screening using HMMER `hmmscan`.

5. Candidate selection using an independent domain E-value threshold of 1e-5.

6. Sequence extraction and multiple sequence alignment using MAFFT.

7. Pairwise amino-acid identity calculations.



**Key findings:**



- 17 Pfam families had significant matches in all four species.

- Nine families had one candidate protein accession in each species.

- A total of 36 candidate protein sequences were selected for the nine-family comparison.



The nine families were:



- 40S_S4_C

- Ribosom_S12_S23

- Ribosomal_S17

- Ribosomal_S2

- Ribosomal_S24e

- Ribosomal_S27

- Ribosomal_S3_C

- Ribosomal_S7

- Ribosomal_S8



Ribosom_S12_S23 showed the highest average pairwise identity at 80.36%.



These are computationally identified candidates and require further biological and experimental validation.



### 7. PTP2 Sequence Analysis



A separate PTP2-related analysis was performed using candidate protein sequences from the four species.



The available outputs include:



- Four-species PTP2 candidate sequences

- MAFFT multiple sequence alignment

- Conserved residue analysis



This analysis is maintained separately from the SSU ribosomal protein family analysis.



## Pfam Annotation Record Interpretation



The supplementary Pfam candidate table contains:



- 321 protein–Pfam annotation records

- 197 unique reference protein IDs



Distribution of Pfam records per protein:



| Pfam records per protein | Number of proteins |

|---:|---:|

| 1 | 120 |

| 2 | 41 |

| 3 | 27 |

| 4 | 7 |

| 5 | 2 |



Multiple records for one protein represent associations with multiple Pfam domains. They should not be interpreted as additional unique proteins.



## Repository Structure



```text

Microsporidia_Comparative_Genomics_4Species/

│

├── README.md

├── .gitignore

│

├── data/

│

├── databases/

│

├── figures/

│

├── notebooks/

│

├── scripts/

│

├── results/

│

├── reports/

│

├── documentation/

│   └── SSU_Analysis_Report.md

│

└── logs/

```



The `results/` directory contains analysis outputs, including comparative protein analysis, functional annotation, orthogroup results, and targeted SSU/PTP2 analysis.



## Software and Tools



| Tool | Application |

|---|---|

| Python | Data processing and analysis |

| Biopython | Biological sequence handling |

| BLASTp | Protein sequence comparison |

| DIAMOND | Protein similarity search and annotation |

| Pfam | Protein family profiles |

| HMMER | Profile-based protein screening |

| MAFFT | Multiple sequence alignment |

| OrthoFinder | Orthogroup inference |

| pandas | Tabular data processing |

| matplotlib | Data visualization |

| NumPy | Numerical analysis |



Exact software versions and command-line parameters should be recorded in the relevant notebooks or methods documentation.



## Reproducibility



To reproduce the analyses:



1. Obtain the original proteomes and genome annotation datasets from their documented sources.

2. Download the required Pfam database release.

3. Install the required bioinformatics tools.

4. Rebuild the necessary HMMER and DIAMOND databases.

5. Run the analysis notebooks and scripts in the documented order.

6. Compare generated outputs with the provided result tables and figures.



Large reference databases and generated index files are not included in this repository. They should be downloaded or regenerated separately.



## Limitations



- Sequence similarity and domain-based screening provide computational evidence, not experimental confirmation.

- Functional annotations depend on the quality and coverage of reference databases.

- A missing DIAMOND annotation does not necessarily indicate that a protein lacks biological function.

- Domain-only Pfam profiles may identify only part of a protein.

- Candidate assignments should be interpreted with sequence coverage, domain architecture, and biological context.



## Research Scope



This repository presents computational comparative genomics and proteomics analyses of four Microsporidia species. It is intended to support transparent documentation, reproducibility, and further investigation of conserved and species-associated proteins.



## Author and Acknowledgement



Research work associated with a Central Silk Board research project.



Institutional acknowledgement, author details, and publication information should be added according to the applicable project and institutional publication requirements.



## License



A repository license will be added after confirming the applicable rights for the code, documentation, and research outputs.

