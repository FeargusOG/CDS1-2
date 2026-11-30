# CDS1-2 [![DOI](https://zenodo.org/badge/961858194.svg)](https://doi.org/10.5281/zenodo.15375417)
Processed scRNA-seq data for CDS1/2 paper (Chan et al., 2025)

Processed scRNA-seq adata: https://drive.google.com/file/d/1-aWa10ct86mHpfFyoaDgX-v3SJIofFSt/view?usp=sharing

## Setup

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git.

   On macOS, the easiest option is to use [Homebrew](https://brew.sh/) if you already have it installed.

   ```bash
   brew install uv git
   ```

2. Clone the repository and install the dependencies. `uv` creates `.venv` using Python 3.13 and the versions in `uv.lock`.

   ```bash
   git clone https://github.com/FeargusOG/CDS1-2.git
   cd CDS1-2
   uv sync --locked
   ```

   Intel and Apple Silicon Macs use the same Python 3.13 environment. The lockfile selects compatible NumPy, Numba and llvmlite versions, and source builds are disabled. For an existing clone, run `git pull` followed by `uv sync --locked` to apply dependency updates.

   Validation covered the full default notebook on an Apple M1 and all three gene analyses using Intel Python under Rosetta on the same Mac.

3. Download [UVmap_Sathya_annotated.h5ad](https://drive.google.com/file/d/1-aWa10ct86mHpfFyoaDgX-v3SJIofFSt/view?usp=sharing) (about 8.2 GB) into the repository directory, beside `UVmap.ipynb`.
4. Run the notebook using either option below, from the repository directory.

   If you open a new terminal, first return to the cloned folder with `cd ~/CDS1-2` (adjust the path if you cloned elsewhere). Run the commands below in the folder containing `pyproject.toml` and `uv.lock`.

   **Interactively in JupyterLab**

   ```bash
   uv run jupyter lab
   ```

   Open `UVmap.ipynb`, select the Python kernel from `.venv`, and run the cells from top to bottom. Keep the terminal running while using JupyterLab. Press Ctrl+C in the terminal to stop it.

   **Run all cells from the command line**

   ```bash
   uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 UVmap.ipynb
   ```

   This runs every cell in order and saves outputs back into `UVmap.ipynb`. Execution stops if a cell fails. The timeout allows 10 minutes per cell. Open the notebook in VS Code or JupyterLab to inspect the results.

Gene outputs are saved in `figures/<gene>/`. The shared atlas UMAP and the CDS1/CDS2 reference plot are saved directly in `figures/`. Leave `RUN_TSNE = False` for the default workflow.

## Analyse another gene

Run the notebook through the `analyse_gene` function definition. Add a code cell below it, using the gene symbol you want to explore.

```python
cds2_summaries = analyse_gene(adata, 'CDS2')
```

Replace `CDS2` with another gene symbol present in the atlas and choose a corresponding variable name. Run the new cell. When running from the command line, save the notebook with the new cell before executing it.

Each call displays a dot plot, an expression UMAP and broad/detailed cell-type tables, and saves `dotplot_CDS2.pdf`, `umap_CDS2.pdf` and five `CDS2_*.csv` summaries in `figures/CDS2/`. The summaries cover cell types, stage, study and sample. The function reports an error if the gene is absent from the atlas.

The returned tables are also available in Python, for example `cds2_summaries['detailed']`. Pass `output_dir='another_folder'` to write to `another_folder/CDS2/`.

The UMAP pairs an expression panel with a cell-type reference panel, using the same coordinates for both. It includes healthy references and tumour samples. In the expression panel, grey cells have no detected expression and positive cells are coloured by `log1p(counts per 10,000)`. Each cell’s gene counts are divided by its total counts across all genes and multiplied by 10,000. Dot plot colours and the `mean_expression` column in the summary tables use the mean of these normalised values across all cells in the group.

## Compare healthy, primary and metastatic samples

Run the final comparison section of the notebook, then use the following call for a gene of interest.

```python
ror1_group_comparisons = compare_sample_groups(adata, 'ROR1')
```

For ROR1, the call saves four figures in `figures/ROR1/`.

- `umap_ROR1_broad_cell_types_by_stage.pdf` pairs the five broad cell groups with expression for each sample origin.
- `dotplot_ROR1_broad_cell_types_by_stage.pdf` compares the same five broad cell groups as the original dot plot across those sample origins.
- `umap_ROR1_detailed_cell_types_by_stage.pdf` pairs detailed cell identities with expression for each sample origin.
- `dotplot_ROR1_detailed_cell_types_by_stage.pdf` compares the detailed cell types across those sample origins.

Each UMAP places the cell identities beside the corresponding expression panel, with matching coordinates and axis limits. Expression panels share a colour scale for the same gene. The Scanpy dot plots show the percentage of cells with detected RNA through dot size and mean normalised expression (counts per 10,000) through colour. The n beside each position gives the cell count for that cell type and stage. The bars on the right give the total across the displayed stages. A grey cross shows a group with no cells. A blank shows zero detection in a group with cells.

The function saves the broad summary to `ROR1_broad_cell_types_by_stage.csv` and returns it as `ror1_group_comparisons['all_cells']`. Detailed cell-type summaries are available in `ror1_group_comparisons['detailed']` and in `ROR1_detailed_cell_types_by_stage.csv` from `analyse_gene`. The notebook includes examples for CNR2, ROR1 and RIC8A.

Sample origin and cell identity are separate labels. A primary or metastatic tumour sample also contains non-malignant cells. These plots retain the supplied annotations, including some cells labelled malignant in Healthy samples in the all-cells view. Summaries pool cells across samples, so samples with more cells contribute more.
