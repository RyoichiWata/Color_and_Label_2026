# Minimal Dataset For Paper Figure Generation

This folder contains the compact dataset needed by:

```text
scripts/generate_paper_figures.py
```

It is meant for collaborators who want to regenerate the manuscript figure
panels without downloading the full `results/` folder.

## How To Use This Folder

In `scripts/generate_paper_figures.py`, keep:

```python
PAPER_FIGURE_DATA_SOURCE_MODE = "minimal"
```

Then run the script from the repository root:

```bash
python scripts/generate_paper_figures.py
```

The generated panels will be written to:

```text
results/manuscript_panels/
```

## What Is Included

```text
paper_minimal_data/
├── input/
│   ├── Sum_dissim_inccoarse.csv
│   └── color_rgb.csv
├── gwot_results/
├── ablation/
├── manifest.csv
└── README.md
```

The `gwot_results/` folder contains the saved GWTune/Optuna study databases and
only the best optimal transport matrix for each plotted group pair.

The `ablation/` folder contains the summary tables for the leave-one-colour-out
analysis and the saved files needed for the remove-lightblue aligned-embedding
panel.

## Regenerating This Folder

If you have the complete local `results/` folder and want to refresh this
minimal dataset, set the script to:

```python
PAPER_FIGURE_DATA_SOURCE_MODE = "results"
```

Then run:

```bash
python scripts/generate_paper_figures.py
```

The script will recreate or update `paper_minimal_data/` while generating the
paper panels.

See `README_PAPER_FIGURES.md` in the repository root for the full workflow.
