# Baseline (nnUNet default)

Each model is trained with 5 folds.

## Mean dice per class

| Model - Class | 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 0.932 | 0.888 | 0.911 | 0.778 | 0.949 |
| 3D fullres   |       |       |       |       |       |
| 2D           |       |       |       |       |       |
| Ensemble ... |       |       |       |       |       |

## Hausdorff Distance [mm ?] (100 and 95 percentile) per class

| Model - Class | 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 11.35 / 2.56 | 9.64 / 3.39 | 14.41 / 4.08 | 11.78 / 5.94 | 14.85 / 2.31 |
| 3D fullres   |       |       |       |       |       |
| 2D           |       |       |       |       |       |
| Ensemble ... |       |       |       |       |       |

## Average Symmetric Surface Distance [mm ?] per class

| Model - Class | 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 0.72 | 0.99 | 1.01 | 1.60 | 0.71 |
| 3D fullres   |       |       |       |       |       |
| 2D           |       |       |       |       |       |
| Ensemble ... |       |       |       |       |       |