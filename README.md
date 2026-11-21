# neurometabench

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24409322.svg)](https://doi.org/10.5281/zenodo.24409322)

**neurometabench** is a structured dataset of neuroimaging meta-analyses designed to benchmark methods for automatically reconstructing meta-analyses using AI.

It links expert curation records across the stages of a systematic review: the review's stated search and eligibility criteria, its research-article inclusion decisions, the individual analyses selected for each meta-analysis, and a reference map built from those analyses. The initial set of meta-analyses was sourced primarily from Dr. Angie Laird’s laboratory.

---

## Contents

The records are organised in three tiers, linked by the review article's PMID (`meta_pmid`) and each research article's PMID (`study_pmid`, with DOI as a fallback).

| Tier | Files | What they hold |
|---|---|---|
| Protocol | `data/meta_datasets.csv` | One row per registered review article: topic, method, modality, search, inclusion and exclusion criteria, and record counts, as stated in the publication |
| Inclusion | `data/included_studies.csv` | The research articles each review included |
| | `data/all_studies.csv`, `data/all_studies_annotated*.csv` | Candidate search pools, with screening decisions and reasons where the authors provided them |
| Analysis | `data/nimads/<project>/merged/nimads_studyset.json` | Analyses and coordinates in [NiMADS](https://github.com/neurostuff/NIMADS) format, grouped by research article |
| | `data/nimads/<project>/merged/nimads_annotation.json` | Each analysis's membership in the review's meta-analyses |
| | `data/selected_targets.csv` | The 35 meta-analyses used as benchmark targets |

Also included:

- **`data/brain_mask_mni152_2mm.nii.gz`:** the MNI152 2 mm brain mask used for the reference maps.
- **`raw/meta-datasets/`:** the source files as received, such as Sleuth coordinate files and spreadsheets. Copies of the source papers themselves are not distributed.
- **`raw/fuzzy_match_study_to_pmcid/`:** the reviewed matches linking coordinate entries to publications.

## Reference maps

Each benchmark meta-analysis has an MKDA reference map (10 mm kernel, approximate null, FDR q = 0.05, NiMARE 0.21.0). The maps are not tracked in git: the v1.0 archive on [Zenodo](https://doi.org/10.5281/zenodo.24409323) includes them under `analysis/<project>/<target>/`. To rebuild them:

```bash
pixi run -e nimare021 python scripts/run_meta_analyses.py
```

## Scripts

- `convert_sleuth_to_nimads.py`, `convert_dementia_xlsx_to_nimads.py`: convert source coordinate files to NiMADS
- `fuzzy_match_analysis_to_pmid.py`: match converted entries to the review's included PMIDs, for human review
- `normalize_spreadsheet.py`, `merge_annotations.py`: normalise the screening spreadsheet and merge its decisions into the candidate-pool table
- `fetch_titles.py`, `pre_process.py`: add titles, years and first authors to PMID tables, and convert PMIDs to PMCIDs
- `run_meta_analyses.py`, `nimads_meta.py`, `map_mask.py`: build the reference maps

The data paper's analyses and figures live in the companion repo [nmb-paper](https://github.com/adelavega/nmb-paper). It expects this checkout beside it as `../neurometabench`, or at the path in `NMB_ROOT`.

## Citation

The v1.0 release, with the reference maps, is archived on Zenodo:

> de la Vega, A., Kent, J. D., Yang, A., Guarnera, S. C., Louis, R., Morawetz, C., & Laird, A. R. (2026). *NeuroMetaBench: An expert-curated benchmark for evaluating automated neuroimaging meta-analysis* (v1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24409323

https://doi.org/10.5281/zenodo.24409322 always resolves to the latest version.

## License

MIT; see [LICENSE](LICENSE).
