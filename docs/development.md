# Development guide

## Notebook map

| Notebook | Representation |
| --- | --- |
| [AAC_model.ipynb](../Models/AAC_model.ipynb) | Amino acid composition |
| [DPC_model.ipynb](../Models/DPC_model.ipynb) | Dipeptide composition |
| [TPC_model.ipynb](../Models/TPC_model.ipynb) | Tripeptide composition |
| [PAAC_model.ipynb](../Models/PAAC_model.ipynb) | Pseudo amino acid composition and artifact saving |
| [Hybrid.ipynb](../Models/Hybrid.ipynb) | Combined AAC, DPC, TPC and PAAC tables |

The notebooks record data loading, class labels, resampling, feature selection, classifier comparisons, parameter searches and evaluation. Candidate classifiers include logistic regression, nearest neighbours, support vector machines, Gaussian Naive Bayes, decision trees and ensemble methods.

## Files and execution context

The notebooks refer to `../Features/`, so their working directory should be `Models/`. Supporting notebooks in `Scripts/` cover sequence extraction and figure preparation. Some refer to intermediate files that are absent from this archive and may require the original working environment.

The original notebooks are historical research records. Review cells before running them because some write figures or overwrite saved artifacts.

## Python dependencies

The imports indicate the following packages.

| Purpose | Packages |
| --- | --- |
| Tables and numerical work | pandas, NumPy |
| Machine learning | scikit-learn, imbalanced-learn |
| Plotting | Matplotlib, scikit-plot |
| Supporting notebooks | Biopython, Pillow |
| Notebook interface | Jupyter Notebook or JupyterLab |

The original package versions are not recorded here. Older notebooks and pickles may require compatible historical versions. The table is an inventory of imports and does not establish a tested environment.

## Data availability

The local archive contains FASTA files and tab-separated feature tables. These files are included by the current Git ignore rules. Confirm permissions and obtain the appropriate study files before attempting to run the notebooks. The publication provides the scientific context for dataset construction.
