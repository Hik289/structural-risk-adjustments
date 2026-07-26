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

## Abstract

This repository is a conference-style artifact for structural risk adjustment and index-enhancement simulations. It packages the code and notes needed to inspect the central research question: How do structural constraints reshape factor-risk exposure and index-enhancement outcomes? The emphasis is on transparent entry points, reproducible execution, and clear separation between code, local data, and generated outputs.

## Artifact at a Glance

| Item | Details |
| --- | --- |
| Research question | How do structural constraints reshape factor-risk exposure and index-enhancement outcomes? |
| Primary artifact | MATLAB scripts for exposure, covariance, neutralization, enhancement, and simulation. |
| Main entry points | `step1_factor_expo.m` through `step8_simulate_batch.m` |
| Expected outputs | Risk-adjusted weights, simulation tables, and performance diagnostics. |

## Repository Structure

| Item | Details |
| --- | --- |
| `step1_factor_expo.m` | factor exposure construction. |
| `step2_cov_estimate.m`, `step3_predict_demo.m` | risk estimation and prediction steps. |
| `step4_neutral_test.m` | neutralization test for structural controls. |
| `step5_enhance_demo.m`, `step6_enhance_test.m` | index-enhancement experiments. |
| `step7_simulate_test.m`, `step8_simulate_batch.m` | single-run and batch simulation scripts. |

## Reproducibility Protocol

1. `git clone git@github.com:Hik289/structural-risk-adjustments.git`
2. Open MATLAB and add the repository root plus `utils/` to the path.
3. Run the numbered scripts in order when reproducing the complete workflow.
4. Record the data window, random seed, software versions, machine type, and exact command used for any full rerun.
5. Store regenerated figures, tables, checkpoints, or reports under the existing result folders instead of overwriting raw inputs.

## Evaluation Protocol

| Step | Reviewer-facing check |
| --- | --- |
| Environment | Confirm the listed runtime or notebook environment starts without modifying tracked files. |
| Minimal run | Execute the smallest entry point before launching longer experiments. |
| Output check | Compare regenerated files with the expected figures, tables, logs, or reports named in this README. |
| Extension check | Add new runs as separate scripts, notebooks, or result folders with explicit names. |

## Expected Results

- The main scripts or notebooks should regenerate the project-specific artifacts listed in **Artifact at a Glance**.
- Outputs should be traceable to a command, parameter setting, and data window.
- Any private data path or machine-specific setting should be documented before sharing the artifact externally.

## Paper or Reference

Related paper: [https://arxiv.org/abs/2311.06667](https://arxiv.org/abs/2311.06667). Use this paper as the external reference for the method and experiments.

## Citation

If this repository supports a paper, cite the paper first and the artifact version second. If no paper is attached, cite the repository snapshot used in the experiment.

```bibtex
@misc{structural_risk_adjustments_artifact_2026,
  title = {{Structural Risk Adjustments}},
  author = {Hik289},
  year = {2026},
  howpublished = {\url{https://github.com/Hik289/structural-risk-adjustments}},
  note = {Conference-style research artifact}
}
```

## License

No explicit license file is included yet. Add one before public reuse, redistribution, or package release.

## Reviewer Checklist

| Claim | How to inspect it |
| --- | --- |
| Code availability | Code and notebooks are present in the repository. |
| Reproducibility | The protocol above gives the expected setup and run order. |
| Result traceability | Generated outputs should live in named result, report, log, or output folders. |
| Extensibility | New experiments should preserve existing artifacts and add clearly named outputs. |
