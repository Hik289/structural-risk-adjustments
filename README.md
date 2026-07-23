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

The overview figure connects factor exposures, covariance estimation, structural constraints, risk adjustment, portfolio weights, and performance diagnostics into a single research workflow.

## Overview

Structural Risk Adjustments implements a MATLAB workflow for estimating factor exposures, adjusting structural risk, and evaluating index-enhancement simulations. Numbered scripts make the research path auditable from exposure estimation through batch simulation.

## What Is Included

- `step1_factor_expo.m`: factor exposure construction.
- `step2_cov_estimate.m`, `step3_predict_demo.m`: risk estimation and prediction steps.
- `step4_neutral_test.m`: neutralization test for structural controls.
- `step5_enhance_demo.m`, `step6_enhance_test.m`: index-enhancement experiments.
- `step7_simulate_test.m`, `step8_simulate_batch.m`: single-run and batch simulation scripts.

## Quick Start

1. `git clone git@github.com:Hik289/structural-risk-adjustments.git`
2. Open MATLAB and add the repository root plus `utils/` to the path.
3. Run the numbered scripts in order when reproducing the complete workflow.

## Suggested Workflow

1. Start with the smallest runnable script or notebook listed above.
2. Keep raw data paths and credentials outside the repository.
3. Save generated figures, tables, and reports under the existing result folders.
4. When an experiment becomes stable, record the exact data window, parameters, and command used to reproduce it.

## Repository Map

- `assets/readme-figure.png`: README overview figure.
- Project scripts and notebooks: core research entry points.
- Result or report folders: generated artifacts used for analysis and review.

## Paper or Reference

Related paper: [https://arxiv.org/abs/2311.06667](https://arxiv.org/abs/2311.06667). Use this paper as the external reference for the method and experiments.

## License

No explicit license file is included yet. Add one before public reuse, redistribution, or package release.

## Maintenance Notes

- Add a pinned environment file if this project is prepared for external installation.
- Keep large datasets outside Git and document where each script expects them locally.
- Prefer small, named experiment outputs over overwriting shared result files.
