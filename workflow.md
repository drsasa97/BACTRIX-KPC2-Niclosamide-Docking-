# Bactrix Validation Workflow

## AI-Guided Drug Repurposing + Molecular Docking Pipeline for AMR Pathogens

# workflow.md

# BACTRIX Docking Workflow: Niclosamide vs KPC-2 Carbapenemase

## Objective

To evaluate the binding potential of Niclosamide, an AI-prioritized repurposing candidate from the BACTRIX platform, against KPC-2 carbapenemase using molecular docking.

---

## DISCLAIMER

Docking score does not prove biological inhibition. Experimental validation is required. This project is intended for research and educational purposes. Docking outputs are predictive computational results and should not be interpreted as confirmed biological efficacy without laboratory validation.

---

## Step 1: Protein Selection

**Target:** KPC-2 carbapenemase  
**PDB ID:** 2OV5

Why selected:

- Clinically relevant carbapenem resistance enzyme
- Structural data publicly available
- Suitable for ligand-pocket docking studies

---

## Step 2: Protein Preparation

Input file:

2OV5.pdb

Preparation steps:

- Removed crystallographic water molecules
- Removed BCN buffer molecules
- Added polar hydrogens
- Added Kollman charges
- Exported receptor file:

2OV5_clean.pdb

Software used:

- AutoDockTools

---

## Step 3: Ligand Selection

**Ligand:** Niclosamide

Source:

- PubChem (CID 4477)

Rationale:

- Prioritized by BACTRIX AI framework
- Known drug with repurposing potential
- Reported antimicrobial and membrane-disruptive properties

---

## Step 4: Ligand Preparation

Input:

niclosamide.sdf

Preparation steps:

- Converted to PDB using Open Babel
- Added hydrogens
- Added Gasteiger charges
- Defined torsional flexibility
- Exported ligand:

niclosamide.pdbqt

Software used:

- Open Babel
- AutoDockTools

---

## Step 5: Binding Pocket Determination

Original crystal structure contained BCN molecules in a ligand-accessible pocket.

Pocket center estimated using BCN A 501 atom coordinates.

Final grid center:

X = 57.9  
Y = -23.3  
Z = -1.6

Grid box size:

22 × 22 × 22 Å

---

## Step 6: Docking Parameters

Configuration:

receptor = kpc2_clean.pdbqt  
ligand = niclosamide.pdbqt

center_x = 57.9  
center_y = -23.3  
center_z = -1.6

size_x = 22  
size_y = 22  
size_z = 22

exhaustiveness = 16  
num_modes = 9

Software:

- AutoDock Vina v1.2.7

---

## Step 7: Docking Command

vina --config config.txt --out docking_niclosamide_kpc2_result.pdbqt > docking_niclosamide_kpc2_log.txt

---

## Step 8: Results Analysis

Best docking affinity obtained:

-7.59 kcal/mol

Top ranked poses:

1. -7.588 kcal/mol  
2. -7.534 kcal/mol  
3. -7.364 kcal/mol  
4. -7.132 kcal/mol  
5. -7.095 kcal/mol

Observations:

- Multiple poses clustered in a similar energy range
- Indicates stable docking convergence
- Suggests favorable predicted interaction of Niclosamide with the selected KPC-2 pocket

Files generated:

- docking_niclosamide_kpc2_result.pdbqt
- docking_niclosamide_kpc2_log.txt

Interpretation:

A score near -7.6 kcal/mol suggests moderate-to-good predicted binding affinity in this docking model.

---

## Step 9: Project Attribution and Repository Information

### Repository Title

BACTRIX KPC-2 Niclosamide Docking Study

### Author

Aman Sriadibhatla  
Co-founder, BACTRIX

### Framework Citation

Referencing the AI prioritization platform used in candidate selection:

Timoulali, O. (2026). *Bactrix: AI Multi-Agent Platform for Antimicrobial Drug Repurposing*. https://bactrix.com

### License

This repository is distributed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

### Suggested Repository Files

- README.md
- workflow.md
- bactrix_validation.md
- LICENSE
- .gitignore
- config.txt
- data/
- prepared/
- results/

---





