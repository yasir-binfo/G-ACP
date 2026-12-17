# Saved model artifacts

| File | Role documented in the PAAC notebook |
| --- | --- |
| [G-ACP.pkl](../Models/G-ACP.pkl) | Serialized optimized classifier (`model_opt`) |
| [FS](../Models/FS) | Serialized feature selector (`kbest`) |

The final cells of [PAAC_model.ipynb](../Models/PAAC_model.ipynb) write these filenames. The notebook defines the optimized classifier using Extra Trees and the selector using an ANOVA F score. This establishes the intended provenance of the files. The binary contents and environment compatibility have not been independently verified.

## Compatibility and handling

The notebook applies the selector to PAAC feature tables before passing the selected columns to the classifier. Matching the original feature definitions, order and preprocessing is essential. The selector and classifier should be kept together.

Python pickle files can execute code during loading. Only load artifacts from a trusted source in an appropriate environment. scikit-learn serialization can be version-sensitive. The original dependency versions and a verified standalone prediction interface are not included in this archive.

The model is intended for research exploration. A score does not establish therapeutic activity or safety.
