# Evaluation notes

## Published results

The [paper](https://doi.org/10.1080/07391102.2024.2323141) reports test accuracy of 0.99 for Naïve Bayes with TPC and hybrid features, and external-validation accuracy of 0.94 for Extra Trees with PAAC. These figures refer to different representations and evaluation sets.

## Limitations visible in the archive

The development notebooks apply SMOTE before the initial train/test split. Synthetic examples can therefore carry information across the split, potentially making test estimates optimistic. Feature selection is fitted on the training partition before cross-validation, so validation folds can influence feature selection during model comparison.

The magnitude of any resulting bias has not been quantified here. The archived notebooks and paper are preserved as historical records. Independent evaluation would be needed to establish performance under a leakage-controlled design.

## Interpretation

The reported metrics describe the study datasets. They do not establish performance on all peptide populations or demonstrate clinical benefit. Dataset composition, sequence similarity and external-set independence should be considered when interpreting results.
