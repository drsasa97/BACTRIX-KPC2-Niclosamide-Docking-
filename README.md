# BACTRIX: AI AGENTS AGAINST SUPERBUGS: Docking of Niclosamide Against KPC-2 Carbapenemase

## Overview
This repository contains a molecular docking study of Niclosamide against KPC-2 carbapenemase (PDB ID: 2OV5) using AutoDock Vina.

Niclosamide was prioritized through the BACTRIX antimicrobial drug repurposing framework.

## Objective
To evaluate whether Niclosamide may bind favorably to KPC-2 beta-lactamase, a resistance-associated carbapenemase enzyme.

## Methods
- Protein source: PDB 2OV5
- BCN crystallographic ligand removed
- Receptor prepared using MGLTools
- Ligand prepared from PubChem structure
- Docking performed using AutoDock Vina v1.2.7

## Docking Parameters
Center:
- X = 57.9
- Y = -23.3
- Z = -1.6

Box Size:
- 22 x 22 x 22 Å

Exhaustiveness:
- 16

## Results
Best docking affinity:

-7.59 kcal/mol

Repeated docking runs produced similar values, suggesting stable convergence.

## Files Included
- kpc2.pdbqt
- niclosamide.pdbqt
- config.txt
- docking log
- docking result pose

## Citation
If referencing the prioritization framework, cite:

Timoulali, O. (2026). Bactrix: AI Multi-Agent Platform for Antimicrobial Drug Repurposing. https://bactrix.com

## Disclaimer
Docking scores are predictive only and do not confirm biological inhibition. Experimental validation is required.

## Limitations
Docking score alone does not prove biological inhibition. Further MD simulation, enzyme assay, MIC testing, and synergy experiments are required.

## Future Work
- Redocking known inhibitors
- Comparative screening
- Molecular dynamics
- Wet-lab validation

## Author
Sri Adibhatla Sai Aman
Co-Founder / Research Lead, BACTRIX

This repository is licensed under CC BY 4.0.