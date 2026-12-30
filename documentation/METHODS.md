# Methods

## 1. Study Design

A comparative genomics analysis was performed using the predicted proteomes of four microsporidian species:

1. *Nosema bombycis* CQ1
2. *Nosema granulosis*
3. *Vairimorpha ceranae*
4. *Encephalitozoon intestinalis*

The analysis included genome and proteome statistics, interspecies protein similarity, conserved protein identification, functional annotation, orthogroup analysis, and targeted Pfam-based analyses.

## 2. Data Collection

Genome assemblies and their associated annotation files were obtained from the National Center for Biotechnology Information (NCBI).

The assembly accessions used were:

| Species | Assembly accession |
|---|---|
| *Nosema bombycis* CQ1 | `GCA_000383075.1` |
| *Nosema granulosis* | `GCA_015832245.1` |
| *Vairimorpha ceranae* | `GCA_004919615.1` |
| *Encephalitozoon intestinalis* | `GCF_000146465.1` |

The downloaded files included genomic FASTA sequences, GFF annotation files, predicted protein FASTA sequences, and translated CDS FASTA sequences.

## 3. Genome and Proteome Statistics

Genome and proteome characteristics were examined for all four species.

The analysis included:

- Total genome size
- GC content
- Number of scaffolds
- Scaffold N50 and L50
- Largest scaffold length
- Total number of predicted proteins

Python-based scripts and notebooks were used to calculate and compare these statistics.

## 4. Protein Sequence Similarity Analysis

BLASTp was used to compare the predicted protein sequences of *Nosema bombycis* CQ1 against the proteomes of the other three species.

The comparisons included:

- *Nosema granulosis*
- *Vairimorpha ceranae*
- *Encephalitozoon intestinalis*

Protein similarity was evaluated using percentage identity, query coverage, subject coverage, bit score, and E-value.

Candidate proteins were grouped into four percentage-identity categories:

- 1–25%
- 26–50%
- 51–75%
- 76–100%

Proteins with qualifying matches across all three comparison species were further examined to identify conserved candidates.

## 5. Functional Annotation

DIAMOND was used to search candidate protein sequences against a UniProt-derived reference protein database.

The resulting alignments were examined to identify potential functional matches.

The annotation workflow included:

- Alignment quality filtering
- Selection of the best available hit for each protein
- Retrieval of protein descriptions and available functional information
- Integration of annotation results into a master functional annotation table

The master table retained all 279 candidate proteins. Of these, 219 had qualifying DIAMOND best-hit annotations. Candidates without qualifying annotations were retained rather than discarded.

## 6. Orthogroup Analysis

OrthoFinder was used to identify orthogroups among the predicted proteomes of the four microsporidian species.

The analysis was used to examine:

- Total orthogroups
- Orthogroups shared by all four species
- Species-specific orthogroups
- Protein distribution among orthogroups

The resulting orthogroup data were further examined using Python-based analysis and visualization.

## 7. Pfam Domain Analysis

Pfam-based protein domain analysis was performed to identify conserved protein families among the four species.

HMMER-based profile searches were used to examine candidate protein sequences against Pfam profiles.

The resulting matches were evaluated to identify protein families represented across all four species. Candidate proteins were subsequently selected for targeted analyses.

## 8. Targeted SSU-Associated Protein Analysis

Candidate proteins associated with selected ribosomal Pfam families were examined across the four species.

The analysis included:

- Identification of shared Pfam families
- Selection of candidate protein sequences
- Extraction of corresponding FASTA sequences
- Multiple sequence alignment using MAFFT
- Examination of sequence conservation and pairwise identity

The analysis focused on nine Pfam families for which candidate sequences were identified across all four species.

## 9. Targeted PTP2 Analysis

A separate targeted analysis was conducted using the PTP2-associated Pfam family PF17022.

Candidate sequences were identified through Pfam/HMMER-based searches and examined across the four microsporidian species.

The selected sequences were extracted and subjected to multiple sequence alignment to investigate conserved regions and sequence-level similarities.

## 10. Data Processing and Visualization

Python-based Jupyter notebooks were used for data processing, tabulation, statistical summaries, and graphical representation.

The visualizations included genome and proteome comparisons, protein similarity summaries, and orthogroup distributions.

Intermediate and final outputs were organized into the project results and figures directories.

## 11. Reproducibility

The analysis is organized into separate Jupyter notebooks and associated result directories.

The input genome assemblies are identified by their NCBI accession numbers. Software versions, command-line parameters, database release information, and exact execution settings should be recorded alongside the corresponding analysis notebooks or in supplementary documentation.

**Note:** The results represent computational comparisons and candidate identification. Sequence similarity and Pfam matches alone do not establish experimentally validated biological function.