# Perceptually Grounded Chain-of-Navigation for RGB-only VLN

LaTeX source and experimental materials for the paper *"Perceptually Grounded
Chain-of-Navigation for RGB-only Vision-Language Navigation: Design-Space
Exploration and Interim Findings"* (IEEEtran, two-column conference format).

## Contents
- `main.tex` — paper source
- `references.bib` — bibliography
- `figures/` — Habitat RGB observation crops and coordinate-based trajectory data
- `PAPER_EVIDENCE.md` — verified experimental numbers and their source runs
- `PAPER_TODO.md` — open items before submission

## Experiments
- Baseline navigation on R2R VLN-CE (val_unseen) with an inserted obstacle.
- Obstacle appearance sensitivity: black vs. mid-gray box (exact McNemar, n=91).
- Planner–policy fusion, analyzed per obstacle condition against matched baselines.
- Per-object success rates across 15 real-object obstacle meshes.
- Qualitative failure-case and coordinate-based trajectory analysis.

All reported numbers are computed over a fixed 91-episode obstacle subset of
R2R VLN-CE val_unseen; see `PAPER_EVIDENCE.md` for sources.

## Build
Compile `main.tex` with pdfLaTeX + BibTeX (e.g., on Overleaf). Requires IEEEtran
and booktabs, pgfplots, tikz, multirow, algorithm/algpseudocode.

## License
Apache License 2.0 — see `LICENSE` and `NOTICE`.
