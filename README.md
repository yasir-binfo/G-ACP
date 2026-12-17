# G-ACP

**Machine learning research on gastric anticancer peptide classification.**

G-ACP explores how peptide sequence descriptors and conventional machine learning models can distinguish labelled anticancer peptides (ACPs) from non-ACPs. This repository documents the published study, the model-development notebooks and the saved model artifacts.

[Published study](https://doi.org/10.1080/07391102.2024.2323141) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/38450672/) · [Original public repository](https://github.com/humeraazad10/G-ACP)

## Repository guide

| Location | Contents |
| --- | --- |
| [Models/](Models/) | Development notebooks and saved artifacts, including `G-ACP.pkl` and `FS` |
| `Dataset/` | Archived peptide datasets and clustering outputs |
| `Features/` | Archived tabular sequence descriptors |
| [Scripts/](Scripts/) | Supporting data preparation and plotting notebooks |
| `Writing/` (local only) | Study figures and presentation materials |
| [docs/](docs/) | Model artifacts, development workflow and evaluation notes |

Literature, writing materials and the portfolio guide are excluded from Git by default. See [sharing and release notes](GITHUB_RELEASE.md) for availability and permissions.

## Study at a glance

The study compared amino acid composition (AAC), dipeptide composition (DPC), tripeptide composition (TPC), pseudo amino acid composition (PAAC) and a hybrid representation. The paper reports 0.99 test accuracy for Naïve Bayes with TPC and hybrid features, and 0.94 external-validation accuracy for Extra Trees with PAAC. These are results reported by the authors for their respective evaluations.

The PAAC notebook contains the save statements for the classifier and its feature selector. See [saved model artifacts](docs/model-artifacts.md) for provenance and compatibility notes.

## Explore the work

1. Read the [development guide](docs/development.md) for the notebook map and dependencies.
2. Review the [model artifact notes](docs/model-artifacts.md) before handling the saved files.
3. Read the [evaluation notes](docs/evaluation.md) when interpreting performance.

G-ACP is a research classifier. Predictions require experimental validation and are not evidence of clinical efficacy.

## Citation

Azad H, Akbar MY, Sarfraz J, Haider W, Riaz MN, Ali GM, Ghazanfar S. G-ACP: a machine learning approach to the prediction of therapeutic peptides for gastric cancer. *Journal of Biomolecular Structure and Dynamics*. 2025;43(16):8869–8882. [doi:10.1080/07391102.2024.2323141](https://doi.org/10.1080/07391102.2024.2323141).

Published online 7 March 2024.
