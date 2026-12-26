# Dataset Folder (`data/`)

This folder contains the official NSL-KDD benchmark files (Canadian Institute for Cybersecurity, University of New Brunswick) used by `notebooks/NSL_KDD_Full_Pipeline.ipynb`:

- **`KDDTrain+_20Percent.txt`** — Official 20% training subset (25,192 rows, 43 columns; ~3.6 MB)
- **`KDDTest+.txt`** — Official hold-out testing set (22,544 rows, 43 columns; ~3.3 MB), containing both known attack subtypes and unseen (zero-day) attack subtypes not present in the training set.

> **Note:** Both raw `.txt` files have no header row. `NSL_KDD_Full_Pipeline.ipynb` automatically assigns all 43 official column names (41 features + `label` + `difficulty_level`).
