# Release checklist — not yet published

- [x] Five compact notebooks authored; code-cell syntax checked.
- [x] User reported successful execution of notebooks 01–05 on the processing server.
- [x] All five notebooks completed successfully from the cloned repository using the fresh-kernel procedure on 28 November 2026.
- [ ] Use updated Notebook 03 export numbering: harmonized connectivity is manuscript Figure 5.
- [ ] Inspect exported figures at publication size, including Figure 6 legend/date separation.
- [ ] Compare Table 1 and Table A3 values and rounding with the final manuscript.
- [ ] Select one final run per notebook; record its folder and hashes below.
- [ ] Complete existing-evidence coverage for Figure 4, Tables A1/A2 and processing diagnostics.
- [ ] Capture a frozen analysis environment from the successful Jupyter environment; keep processing environment versions distinct.
- [ ] Inspect notebooks and outputs for credentials and unnecessary personal/server information.
- [ ] Choose code license and confirm derived-data redistribution terms.
- [ ] Prepare archival file inventory and repository release; add actual DOI and links after deposit.
- [ ] Update manuscript data/code availability to describe what is actually public.

## Selected runs reported by the user

These server paths were reported in screenshots/text and have not been inspected directly from this local workspace.

| Notebook | Run under results/ |
|---|---|
| 01 | notebook_01/20261128T105506_421458Z |
| 02 | notebook_02/20261128T111256_076071Z |
| 03 | notebook_03/20261128T112534_423411Z |
| 04 | notebook_04/20261128T113633_350571Z |
| 05 | notebook_05/20261128T115440_257256Z |

Confirm these run identifiers against the actual server directories before archival. Keep only the chosen final scientific products in the release inventory; retain other runs privately for traceability.

## Tested analysis environment

Python 3.13.13; analysis-package versions are recorded in `requirements-tested.txt`. This file is not a complete operating-system or original InSAR-processing environment lock.
