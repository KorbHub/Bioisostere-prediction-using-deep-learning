# Bioisostere prediction with deep learning

Predicting which chemical groups can stand in for each other in a drug molecule.

A worked example from a research project I did in 2022. The full research cannot be published, so this notebook shows the method end to end on public data.

## Why

Medicinal chemists improve a drug candidate by swapping one substituent for another that keeps the activity but fixes a problem: solubility, metabolism, patent space. Groups that can be exchanged this way are called bioisosteres, and which swaps work is mostly expert knowledge and published precedent. A model trained on known replacements can propose candidates for a group nobody has written about.

## Data

Substituents and their analogues extracted from the ChEMBL database, about 2,100 rows. Each row is one substituent in SMILES form together with up to 20 analogues already known to replace it.

## Method

1. **Features.** RDKit molecular descriptors for every substituent, around 200 per structure.
2. **Dimension reduction.** PCA over the descriptors; the leading components carry almost all of the variance.
3. **Labels.** A multi-hot matrix: for each substituent, a 1 in the column of each analogue known to replace it, 0 everywhere else. The task is therefore multi-label, not single-class.
4. **Model.** A Keras feed-forward network trained with binary cross-entropy to predict that matrix.

The output is a probability for each candidate analogue, so the trained model can be asked which groups are the most likely replacements for a given substituent.

## What this notebook does and does not do

- It runs the whole pipeline, from SMILES to predicted probabilities.
- It stops there. There is no held-out evaluation in this notebook, so nothing here measures how good the suggestions are.
- It reads the dataset from a local path, so you need your own copy of the source file to run it.
- The network is wide for a dataset of this size, and the number of principal components kept is at the low end. Both are worth revisiting before anyone reads the probabilities as a ranking.
