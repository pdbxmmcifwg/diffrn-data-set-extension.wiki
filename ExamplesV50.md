# Introduction

A list of example files for discussion of extensions to [[v50|https://github.com/wwpdb-dictionaries/mmcif_pdbx]].

## Global Phasing examples

These are the result of running [[autoPROC|https://www.globalphasing.com/autoproc/]] for data-processing, followed by [[BUSTER|https://www.globalphasing.com/buster/]] for refinement and a final step (to combine the information from data-processing and model refinement).

### 20201215

See also [[here|https://github.com/pkeller/mmcif_pdbx]]. Running (for 5E73: [[RCSB|https://www.rcsb.org/structure/5E73]], [[PDBe|https://www.ebi.ac.uk/pdbe/entry/pdb/5E73]], [[PDBj|https://pdbj.org/mine/summary/5e74]]).

```
process -I Images -d process.01

refine  -RB -autoncs -sim_swap_equiv -p 5e73.pdb -m process.01/truncate-unique.mtz          -l UO1.grade.cif -d refine-iso.01
refine  -RB -autoncs -sim_swap_equiv -p 5e73.pdb -m process.01/staraniso_alldata-unique.mtz -l UO1.grade.cif -d refine-aniso.01

( cd refine-iso.01   && aB_deposition_combine -aP ../process.01 )
( cd refine-aniso.01 && aB_deposition_combine -aP ../process.01 )
```
- Isotropic (traditional) analysis:
- Anisotropic (STARANISO) analysis:
