# Data Sources

## 1. Genome Assemblies and Annotation Data

The four microsporidian genome assemblies used in this comparative genomics study were obtained from the National Center for Biotechnology Information (NCBI).

| Species | Assembly accession | NCBI Assembly |
|---|---|---|
| *Nosema bombycis* CQ1 | `GCA_000383075.1` | [NCBI Assembly](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_000383075.1/) |
| *Nosema granulosis* | `GCA_015832245.1` | [NCBI Assembly](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_015832245.1/) |
| *Vairimorpha ceranae* | `GCA_004919615.1` | [NCBI Assembly](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_004919615.1/) |
| *Encephalitozoon intestinalis* | `GCF_000146465.1` | [NCBI Assembly](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000146465.1/) |

## 2. Downloaded Data Files

The following file types were used for each species:

| File type | Description |
|---|---|
| `genomic.fna.gz` | Genome assembly nucleotide sequences |
| `genomic.gff.gz` | Genome feature and annotation information |
| `protein.faa.gz` | Predicted protein sequences |
| `translated_cds.faa.gz` | Translated coding DNA sequences |

The downloaded files are organized under the `data/` directory, separated by species.

## 3. UniProt Reference Database

A UniProt-derived protein reference database was used for functional annotation with DIAMOND.

The project contains the following reference files:

- `databases/UniProt/reference_proteins.faa`
- `databases/UniProt/reference_annotations.tsv`

A DIAMOND-formatted database was also generated for sequence similarity searches:

- `databases/UniProt/reference_proteins.dmnd`

The database file is excluded from Git tracking because it is a generated search index. The reference FASTA and annotation table are retained in the repository.

**Reproducibility note:** Record the UniProt release or download date, source URL, and any filtering applied when preparing the reference database. These details should be verified from the original download records.

## 4. Pfam Database

Pfam protein family profiles were used for protein domain identification and targeted candidate searches.

The local Pfam database was stored under:

`databases/Pfam/`

The large database files and generated search indexes are excluded from Git tracking. Users reproducing the analysis should obtain the corresponding Pfam release and record its version and download date.

Official resource: [Pfam](https://pfam.xfam.org/)

## 5. Software and Analysis Tools

The following tools were used in the computational workflow:

| Tool | Purpose |
|---|---|
| BLASTp | Protein sequence similarity searches |
| DIAMOND | Protein similarity searches against UniProt-derived references |
| OrthoFinder | Orthogroup identification |
| HMMER | Profile-based protein family searches |
| Pfam | Protein family and domain information |
| MAFFT | Multiple sequence alignment |
| Python | Data processing and visualization |
| Jupyter Notebook | Reproducible analysis notebooks |

Exact software versions and command-line parameters should be recorded from the original analysis environment.

## 6. Data Availability and Reuse

The genome assembly accessions listed above provide identifiers for the NCBI input datasets.

The repository includes selected input data, analysis notebooks, figures, and computational results. Large databases and generated search indexes are excluded to avoid unnecessary repository size.

Users should consult the original NCBI, UniProt, and Pfam sources for current database releases and applicable reuse conditions.

## 7. Important Reproducibility Notes

For exact reproduction of the analysis, the following information should be maintained:

- NCBI assembly accessions and versions
- Original download dates
- UniProt release or database download date
- Pfam release and profile database version
- Software versions
- Search parameters and filtering thresholds
- Database preparation commands
- Analysis scripts and notebook execution order

Database updates may change search results. Reproducing the original analysis therefore requires the same reference database releases and relevant search settings.