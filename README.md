# Structural Risk Adjustments

<p align="center">
  <a href="#license"><img src="https://img.shields.io/badge/license-pending-0E7C66.svg" alt="License"></a> <a href="#paper-or-reference"><img src="https://img.shields.io/badge/paper-reference-1F4E79.svg" alt="Paper or reference"></a> <img src="https://img.shields.io/badge/language-MATLAB-E16737.svg" alt="MATLAB"> <a href="https://arxiv.org/abs/2311.06667"><img src="https://img.shields.io/badge/arXiv-2311.06667-B31B1B.svg" alt="arXiv 2311.06667"></a>
</p>

<p align="center">
  <strong>Factor-risk adjustment and index-enhancement workflow for structural portfolio constraints.</strong>
</p>

<p align="center">
  <img src="assets/readme-figure.png" alt="Structural Risk Adjustments overview" width="100%">
</p>

**Figure 1.** The overview figure connects factor exposures, covariance estimation, structural constraints, risk adjustment, portfolio weights, and performance diagnostics into a single research workflow.

## Scope

This repository is organized as a conference-style research artifact for factor-risk adjustment and index-enhancement simulations. Structural Risk Adjustments implements a MATLAB workflow for estimating factor exposures, adjusting structural risk, and evaluating index-enhancement simulations. Numbered scripts make the research path auditable from exposure estimation through batch simulation.

The README is structured for fast inspection by reviewers and future collaborators: it states the artifact scope, the main entry points, the reproduction path, and the outputs that should be checked after a run.

## Artifact Contents

| Component | Role |
| --- | --- |
| `step1_factor_expo.m` | factor exposure construction. |
| `step2_cov_estimate.m`, `step3_predict_demo.m` | risk estimation and prediction steps. |
| `step4_neutral_test.m` | neutralization test for structural controls. |
| `step5_enhance_demo.m`, `step6_enhance_test.m` | index-enhancement experiments. |
| `step7_simulate_test.m`, `step8_simulate_batch.m` | single-run and batch simulation scripts. |

## Reproduction Guide

1. `git clone git@github.com:Hik289/structural-risk-adjustments.git`
2. Open MATLAB and add the repository root plus `utils/` to the path.
3. Run the numbered scripts in order when reproducing the complete workflow.

For a full rerun, record the data window, random seed, software versions, machine type, and command used for each experiment. Keep raw datasets outside Git unless they are small public fixtures.

## Experimental Workflow

| Stage | What to Check |
| --- | --- |
| Setup | Confirm local data paths, environment packages, and any MATLAB or notebook paths before running experiments. |
| Run | Execute the smallest script or notebook first, then scale to the full experiment once outputs match expectations. |
| Inspect | Compare generated figures, logs, tables, and saved result folders against the intended analysis. |
| Extend | Add new experiments as separate scripts or notebooks with explicit names instead of overwriting existing artifacts. |

## Expected Outputs

- Recreated figures, tables, notebooks, reports, or saved result files from the listed entry points.
- A clear mapping from each experiment command to its generated output location.
- Updated notes when a script depends on local data, private paths, or external software.

## Paper or Reference

Related paper: [https://arxiv.org/abs/2311.06667](https://arxiv.org/abs/2311.06667). Use this paper as the external reference for the method and experiments.

## Citation

If this repository supports academic work, cite the linked paper when available. Otherwise cite the repository version used in your experiment.

```bibtex
@misc{structural_risk_adjustments_artifact_2026,
  title = {{Structural Risk Adjustments}},
  author = {Hik289},
  year = {2026},
  howpublished = {\url{https://github.com/Hik289/structural-risk-adjustments}},
  note = {Research artifact}
}
```

## License

No explicit license file is included yet. Add one before public reuse, redistribution, or package release.

## Reviewer Notes

| Item | Status |
| --- | --- |
| Code | Included in this repository. |
| Data | Expected to be configured locally unless a small fixture is committed. |
| Environment | Base dependencies are listed in the reproduction guide; pin a lockfile for archival release. |
| Results | Store generated artifacts under the existing result, report, log, or output folders. |
