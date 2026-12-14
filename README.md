# El Corzo InSAR — derived-data reproducibility

Author: Daniel Felipe Neiva Castelblanco

This package reconstructs the main LOS summaries, connectivity maps, paired period comparisons and local observation histories for the El Corzo Metro Depot study in Bogotá, Colombia. Text and notebook explanations are in English.

## Scope

The starting point is archived derived data: L1 displacement series, original and harmonized observation masks, pixel-level temporal graph diagnostics and period median-correlation rasters. These notebooks do **not** download SLC data, generate CSLC products, run Dolphin, unwrap phase, rerun L1 inversion, or independently rebuild temporal graphs from UNW/CC rasters. Agreement with archived results demonstrates computational reconstruction, not external geodetic accuracy.

## Layout

```
el-corzo-insar/
  README.md
  requirements.txt
  notebooks/                  # five independent notebooks
  data_derived/
    manifests/
    study_area/
    correlation/
    los/
    connectivity/
  results/notebook_01/         # timestamped runs; likewise 02–05
```

## Execution

1. Obtain the derived input files listed in `INPUT_INVENTORY.csv` and preserve the folder structure. The nine required derived input files are included in `data_derived/`.
2. Install the tested analysis-package versions with `python -m pip install -r requirements-tested.txt` in a suitable Python 3.13.13 environment. `requirements.txt` provides the unpinned dependency list. This is a dependency list, not a frozen environment. The versions actually used on the processing server are captured in each run's `provenance.json`.
3. Open Jupyter in the project root and run notebooks 01 through 05, each from a fresh kernel using **Restart Kernel and Run All**. Each notebook can reconstruct its own required state from files.
4. Check all assertions and the final `Checks passed` message. Save executed notebooks. Review exported PNG/PDF figures before using them in the manuscript.
5. Each run writes a new timestamped results directory; previous runs are retained. Record the selected publication run in `RELEASE_CHECKLIST.md`.

All five notebooks completed successfully in the cloned repository on OpenSARLab on 28 November 2026, following the fresh-kernel execution procedure. Required derived inputs are included in `data_derived/`. Tested analysis-package versions are recorded in `requirements-tested.txt` (Python 3.13.13). This verifies execution in that environment; it does not establish compatibility with every platform or external geodetic accuracy.

## Notebook coverage

| Notebook | Product |
|---|---|
| 01 | Inventory, period dates, common-correlation mask: 7,410 of 7,484 AOI cells |
| 02 | Manuscript Figure 3: full-window LOS map, curve and effective support |
| 03 | Manuscript Figure 5: harmonized temporal connectivity; P3 52/51-date sensitivity; 440/505 intersection |
| 04 | Manuscript Table 1 core paired-rate comparisons; original/harmonized OLS diagnostics and rate maps |
| 05 | Manuscript Figure 6 and numerical diagnostics for Table A3; B–P1 15/43-date contrast |

Consult `MANUSCRIPT_COVERAGE.md` for manuscript products outside the scope of this package. Do not claim that these five notebooks reproduce the full processing chain or every manuscript product.


## Publication figure export

`notebooks/PFG_publication_figure_export_v2.ipynb` exports publication versions of Figures 3, 5 and 6 using the analysis notebooks included in this repository. It adjusts figure presentation without introducing new analyses. The cartographic composition of Figure 1 is outside the scope of this package.

## Interpretation

Displacement is relative descending LOS. Negative values alone do not imply vertical subsidence. Finite inversion values and complete temporal connectivity are different properties. Spatial interquartile ranges are not measurement confidence intervals. Formal OLS slope errors omit correlated atmospheric and other systematic errors. The nested 505-pixel subset is spatially selective; it is not an independent validation sample. P3 full-rank percentages depend on its endpoint. No causal construction attribution follows from these diagnostics.

## GitHub and archival data

Analysis code, documentation and the nine required derived input files are maintained together in this GitHub repository. All five notebooks were successfully executed from a cloned copy on OpenSARLab.

The reproducibility package is publicly archived in Zenodo as version v1.0.0, published on 29 November 2026.

Version-specific DOI: https://doi.org/10.5281/zenodo.24639868

Concept DOI (all versions): https://doi.org/10.5281/zenodo.24639867

The archived release provides a permanent, versioned reference for the reproducibility package associated with the manuscript.

## Licensing and citation

The original notebook code and accompanying notebook documentation are licensed under the MIT License; see `LICENSE`.

Files in `data_derived/` are excluded from the MIT License. No additional data reuse license is granted at this stage. Applicable source terms and third-party rights remain in effect.

Retain source attribution for the official study-area boundary and cartographic products. Add the repository release and archival DOI, if assigned, when citing this package.
