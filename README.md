# Graph Neural Networks for MCL-1 Affinity Prediction

Code for the manuscript "Assessing Ligand- and Structure-Aware Graph Neural Networks for MCL-1 Affinity Prediction"(bioRxiv).

The study compares four graph neural network variants (ligand-only, ligand+protein, cross-attention, interaction-aware) for predicting MCL-1 (UniProt Q07820) pKi on five crystal structures (5FDR, 3MK8, 6QYO, 5LOF, 4HW2). Training and internal evaluation use 1,617 ChEMBL compounds; external validation uses a 1,247-compound BindingDB set.

## Contents

- `notebooks/01_MCL1_ChEMBL_Training_Internal_Evaluation.ipynb` - ChEMBL training and internal evaluation
- `notebooks/02_MCL1_BindingDB_External_Validation.ipynb` - BindingDB external validation
- `requirements.txt` - Python dependencies

Notebooks are stored without outputs.

## How to run

The notebooks were run on Google Colab (GPU, Python 3.13) with Google Drive mounted, one structure at a time.

1. Put `MCL1 ChEMBL(NEW).tsv` and `MCL1 BindingDB(new).tsv` in `/content` (data are not included; see ChEMBL and BindingDB for the source records). PDB files are downloaded automatically.
2. Open notebook 1, set `SELECT` to one of the five structures, and run all cells. Models are saved to Google Drive.
3. Open notebook 2, set `SELECT` to the same structure, and run all cells.

Results may differ slightly from the manuscript depending on library versions and hardware.

## Citation

Choudhury, S.S and Natarajan, E. (2026). Evaluating Ligand- and Structure-Aware Graph Neural Networks for MCL-1 Affinity Prediction : Internal and External Benchmarking. bioRxiv. DOI: _[to be added]_ 
## License

MIT (see `LICENSE`). ChEMBL and BindingDB data are subject to their own terms.

