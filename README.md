# Structural Risk Adjustments

<p align="center">
  <a href="#license"><img src="https://img.shields.io/badge/license-pending-0E7C66.svg" alt="License"></a> <a href="#paper-or-reference"><img src="https://img.shields.io/badge/paper-reference-1F4E79.svg" alt="Paper or reference"></a> <img src="https://img.shields.io/badge/language-MATLAB-E16737.svg" alt="MATLAB"> <a href="https://arxiv.org/abs/2311.06667"><img src="https://img.shields.io/badge/arXiv-2311.06667-B31B1B.svg" alt="arXiv 2311.06667"></a>
</p>

<p align="center">
  <strong>Conference-style artifact for structural risk and index-enhancement simulations.</strong>
</p>

<p align="center">
  <img src="assets/readme-figure.png" alt="Structural Risk Adjustments overview" width="100%">
</p>

## Abstract

This repository is organized as a conference-style artifact for structural risk adjustment in portfolio construction. It is written for a reviewer or collaborator who wants to identify the exact entry points, understand the expected outputs, and reproduce the core evidence without reverse-engineering the folder layout. The central question is: **How do structural constraints reshape factor-risk exposure and index-enhancement outcomes?**

## Contribution Summary

- Numbered MATLAB scripts from exposure to simulation.
- Risk adjustment and neutralization steps.
- Batch simulation workflow.

## Artifact at a Glance

| Item | Details |
| --- | --- |
| Research question | How do structural constraints reshape factor-risk exposure and index-enhancement outcomes? |
| Primary contribution | Numbered MATLAB scripts from exposure to simulation; Risk adjustment and neutralization steps; Batch simulation workflow |
| Main entry points | `step1_factor_expo.m` through `step8_simulate_batch.m` |
| Runtime | MATLAB with repository utilities on the path |
| Data expectation | Local factor, benchmark, and portfolio inputs |
| Expected evidence | Risk-adjusted weights, simulation tables, and performance diagnostics |

## Repository Structure

| Item | Details |
| --- | --- |
| Entry points | `step1_factor_expo.m` through `step8_simulate_batch.m` |
| Experiment assets | Local factor, benchmark, and portfolio inputs |
| Generated artifacts | Risk-adjusted weights, simulation tables, and performance diagnostics |
| Documentation role | README records the reproducibility protocol, reviewer-facing checks, and citation metadata |

## Reproducibility Protocol

1. Clone the repository: `git clone git@github.com:Hik289/structural-risk-adjustments.git`.
2. Prepare the runtime listed in **Artifact at a Glance**.
3. Start from the main entry points rather than auxiliary folders.
4. Run the smallest script or notebook first to verify local paths and package versions.
5. Record the command, data window, random seed, machine type, and software versions for each full run.
6. Store regenerated figures, logs, tables, checkpoints, or reports in named output folders so the original artifacts remain inspectable.

## Evaluation Protocol

| Check | Expected reviewer action |
| --- | --- |
| Entry-point clarity | Confirm the listed scripts or notebooks are the natural starting points. |
| Minimal execution | Run a small case before attempting the full experiment. |
| Output traceability | Map every regenerated output back to a command and data setting. |
| Result inspection | Compare generated artifacts with the expected evidence listed above. |
| Extension hygiene | Add new experiments as clearly named scripts, notebooks, or output folders. |

## Expected Results

A successful reproduction should produce or refresh the following evidence: Risk-adjusted weights, simulation tables, and performance diagnostics. If local datasets or machine-specific paths are required, document those paths outside the committed code before sharing the artifact.

## Known Limitations

- Large datasets, private data paths, and machine-specific settings may need local configuration.
- Some historical notebooks or scripts may reflect exploratory runs; prefer the entry points listed above for review.
- For archival release, add a pinned environment file and a small public fixture when possible.

## Paper or Reference

Related paper: [https://arxiv.org/abs/2311.06667](https://arxiv.org/abs/2311.06667). Use the paper as the primary reference and this repository as the accompanying artifact.

## Citation

If a paper is attached, cite the paper first and this artifact second. Otherwise cite the repository snapshot used for the experiment.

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

| Claim | Inspection path |
| --- | --- |
| Code availability | Core scripts, notebooks, and utilities are tracked in this repository. |
| Reproducibility | The protocol above states setup, entry points, and output expectations. |
| Data transparency | Local or private data dependencies should be documented before external release. |
| Result traceability | Generated outputs should live in named result, report, log, checkpoint, or output folders. |
