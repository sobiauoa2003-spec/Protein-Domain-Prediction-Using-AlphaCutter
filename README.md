# Protein Domain Extraction Using AlphaCutter

## Project Overview

This project uses **AlphaCutter** to extract compact globular protein domains from AlphaFold-predicted protein structures. AlphaCutter removes non-globular regions, including long disordered loops and helices, to generate cleaned protein structures suitable for downstream structural bioinformatics analysis.

The workflow produces cleaned PDB structures, extracted protein domain sequences, and domain annotation information.

## Objectives

- Extract compact globular domains from predicted protein structures.
- Remove non-globular regions, including long disordered loops and helices.
- Generate cleaned protein structures in PDB format.
- Extract amino acid sequences of identified domains.
- Organize domain information in a CSV annotation file.

## Methodology

1. **Protein Structure Input:** Use an AlphaFold-predicted protein structure as the input.
2. **Structure Processing:** Apply AlphaCutter to identify and remove non-globular regions.
3. **Domain Extraction:** Extract compact globular domain fragments.
4. **PDB Generation:** Save the cleaned protein domain structure in PDB format.
5. **Sequence Extraction:** Generate FASTA sequences corresponding to the extracted domains.
6. **Domain Annotation:** Export domain information, including chain ID, residue boundaries, domain length, and mean pLDDT score, into a CSV file.

## Output Files

The project generated the following three output files:

| File Name | Description |
|---|---|
| `cleaned_domains.pdb` | Contains the cleaned 3D protein domain structure. |
| `domain_sequences.fasta` | Contains the extracted amino acid sequence in FASTA format. |
| `domain_annotations.csv` | Contains domain annotations, residue positions, domain length, chain information, and mean pLDDT score. |

## Results

The analysis generated the following domain extraction results:

- **Protein Chain:** T
- **Number of Extracted Domains:** 1
- **Domain Identifier:** T1
- **Residue Range:** 1–696
- **Domain Length:** 696 amino acids
- **Mean pLDDT Value:** 0.984195 (as reported in the annotation file)
- **Structure Format:** PDB
- **Sequence Format:** FASTA
- **Annotation Format:** CSV

The extracted domain is available in the cleaned PDB file, with its corresponding amino acid sequence and annotation information provided in separate output files.

## Repository Structure

```text
Protein-Domain-Prediction-Using-AlphaCutter/
│
├── cleaned_domains.pdb
├── domain_sequences.fasta
├── domain_annotations.csv
└── README.md
```

## Applications

The extracted protein domains can support:

- Protein structural analysis
- Globular domain characterization
- Protein structure visualization
- Sequence-based analysis
- Downstream structural bioinformatics research

## Tools and Technologies

- **AlphaCutter:** Protein domain extraction and structural cleaning
- **AlphaFold:** Protein structure prediction
- **PDB:** Three-dimensional protein structure representation
- **FASTA:** Protein sequence representation
- **CSV:** Domain annotation and result storage

## Disclaimer

This project presents computational protein domain extraction results. Further structural validation and biological characterization may be required before drawing functional conclusions.

## Author

**Sobia**

**Field:** Biotechnology and Genetic Engineering
