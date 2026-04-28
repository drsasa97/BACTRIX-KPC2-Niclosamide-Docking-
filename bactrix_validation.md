# bactrix_validation.md

# Validation of BACTRIX Prediction Through Molecular Docking

## Objective

The primary objective of this study was not only to perform docking, but to evaluate whether the BACTRIX AI platform successfully prioritized a chemically plausible antimicrobial repurposing candidate.

BACTRIX ranked Niclosamide as a high-priority compound for antimicrobial repositioning based on multi-agent scoring, mechanistic reasoning, and QSAR consensus.

This docking study was performed as an independent computational validation step.

---

## BACTRIX Prediction Output

### Compound Selected

Niclosamide

### BACTRIX Composite Score

86 / 100

### Confidence

85% Consensus

### Internal Breakdown

- Agent score: 57.0 pts (60%)
- QSAR score: 28.9 pts (40%)

### Predicted Antimicrobial Rationale

- Non-beta-lactam mechanism
- May bypass carbapenemase resistance pathways
- Potential membrane-disruptive behavior
- Novel mechanism compared with standard antibiotics

---

## Independent Docking Validation

### Biological Target

KPC-2 carbapenemase

A clinically important resistance enzyme associated with carbapenem-resistant Enterobacterales.

### Docking Method

Software:

AutoDock Vina v1.2.7

Target structure:

2OV5 (KPC-2 carbapenemase)

Ligand:

Niclosamide

Pocket selected using crystallographic ligand-bound region.

---

## Key Result

### Best Binding Affinity

-7.59 kcal/mol

### Interpretation

This score indicates favorable predicted binding between Niclosamide and the selected KPC-2 ligand pocket.

For a repurposed small molecule, a score in this range is considered computationally meaningful and suitable for follow-up investigation.

---

## Why This Supports BACTRIX

BACTRIX prioritized Niclosamide before docking.

Independent docking then demonstrated:

- favorable protein-ligand interaction
- stable multiple docking poses
- reproducible binding scores
- biologically relevant resistance target engagement

This creates agreement between:

1. AI prioritization  
2. QSAR prediction  
3. Structure-based docking evidence

That alignment strengthens confidence that BACTRIX is selecting rational candidates rather than random compounds.

---

## Scientific Meaning

The result does **not** prove clinical efficacy.

However, it strongly suggests that the BACTRIX ranking system can enrich for compounds worth experimental testing.

That is the real purpose of an AI discovery engine:

reduce wasted screening effort and identify smarter candidates faster.

A rare moment where machines slightly improve human decision-making.

---

## Limitations

- Docking is predictive only
- Enzyme inhibition not experimentally confirmed
- MIC data not generated in this study
- ADMET not reassessed here
- One target does not represent whole-cell biology

---

## Recommended Next Validation Steps

### In Silico

- Molecular dynamics simulation
- MM-GBSA rescoring
- Multi-target docking panel
- Resistance protein benchmarking

### Wet Lab

- MIC against KPC-positive strains
- Checkerboard synergy with carbapenems
- Biofilm inhibition studies
- Time-kill kinetics

---

## Conclusion

This study provides preliminary computational support for the BACTRIX platform.

Niclosamide, selected by BACTRIX with a high composite score (86/100), showed favorable docking against KPC-2 carbapenemase with a best affinity of:

-7.59 kcal/mol

These findings indicate that BACTRIX can generate biologically plausible antimicrobial repurposing hypotheses suitable for further validation.

---

## Citation

Timoulali, O. (2026). *Bactrix: AI Multi-Agent Platform for Antimicrobial Drug Repurposing*. https://bactrix.com

## Author

Sri Adibhatla Sai Aman
Co-Founder BACTRIX/ Research head