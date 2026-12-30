# SSU-Associated Ribosomal Protein Screening: Results

## Objective
Identify candidate SSU-associated ribosomal protein families in the predicted
proteomes of four Microsporidia species and compare their amino-acid sequences.

## Screening
The four input proteomes contained 12,333 predicted proteins in total:
*Nosema bombycis* CQ1 (4,468), *Nosema granulosis* (3,639),
*Vairimorpha ceranae* (2,288), and *Encephalitozoon intestinalis* (1,938).

Selected Pfam-A profiles were extracted and used in HMMER `hmmscan` searches.
Significant domain hits were screened at independent domain E-value <= 1e-5.
Seventeen families had hits in all four species. Nine families had one candidate
accession in each species and were selected for alignment (36 sequences total).

## Sequence comparison
The four sequences within each family were aligned with MAFFT. Six pairwise
species comparisons were calculated per family.

| Family | Average identity (%) | Minimum (%) | Maximum (%) |
|---|---:|---:|---:|
| Ribosom_S12_S23 | 80.36 | 73.57 | 92.86 |
| Ribosomal_S8 | 75.72 | 66.14 | 90.55 |
| Ribosomal_S7 | 72.75 | 63.49 | 94.18 |
| Ribosomal_S27 | 72.34 | 64.19 | 84.78 |
| Ribosomal_S17 | 72.26 | 60.26 | 95.08 |
| Ribosomal_S3_C | 70.09 | 56.54 | 92.99 |
| Ribosomal_S2 | 61.59 | 52.44 | 76.92 |
| Ribosomal_S24e | 58.27 | 41.22 | 81.68 |
| 40S_S4_C | 53.08 | 43.71 | 77.33 |

Ribosom_S12_S23 had the highest average identity (80.36%). No family exceeded
95% identity in all six pairwise comparisons.

## Caveats
The *N. bombycis* CQ1 candidate EOB15500.1 in Ribosom_S12_S23 is 389 aa, while
the corresponding candidates in the other species are approximately 140 aa.
The extended N-terminal region needs investigation. `40S_S4_C` and
`Ribosomal_S3_C` are domain-only profiles. Existing DIAMOND/Pfam validation
tables did not contain the 36 accessions, but those tables represented selected
protein sets. HMMER/Pfam matches are computational evidence; independent
functional verification is still needed.

## Conclusion
Nine candidate SSU-associated ribosomal protein families, represented by 36
accessions across four species, were identified by targeted HMMER/Pfam screening.
Average pairwise identities ranged from 53.08% to 80.36%. These are candidates
for further annotation review and biological validation, not experimentally
confirmed protein identities.
