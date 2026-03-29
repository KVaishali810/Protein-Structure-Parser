# Protein Structure PDB Parser

A Python notebook that parses real PDB structures, extracts
Cα coordinates, builds a distance matrix and contact map.

## What it does
- Downloads real protein structure from RCSB PDB
- Extracts Cα atom coordinates for all residues
- Builds 76x76 distance matrix between all residue pairs
- Generates contact map (threshold = 8Å)
- Plots contacts per residue

## Protein analyzed
- 1UBQ — Ubiquitin (76 amino acids)
- One of the most important proteins in cell biology
- Tags other proteins for proteasomal degradation

## Libraries used
- Biopython — PDB parsing
- numpy — distance matrix calculation
- matplotlib — contact map visualization

## Key results
- Total contacts : 326
- Mean contacts per residue : 8.6
- Most connected residue : ILE-3 (13 contacts)
- Peptide bond length confirmed : ~3.8Å

## Key concepts learned
- PDB file format
- Cα atom extraction
- 3D distance calculation
- Contact map construction
- Protein structure analysis

## Author
K Vaishali
MSc Bioinformatics
