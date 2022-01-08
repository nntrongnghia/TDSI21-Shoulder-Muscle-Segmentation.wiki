# Notes

Each model is trained with 5 folds.
Here are the dimensions of our NIfTI images : 

| Image dimensions | 384 px  | 384 px  | 180 px  |
|--------------|-------|-------|-------|
| Image spacing | 0.6875 mm   |  0.6875 mm    |  0.6875 mm    |

We are working with isotropic voxel dimensions

The different metrics are calculated using a tool coming along the nnUNet framework based upon medpy.

## Test evaluation

- Each cell contains 4 metrics: Dice score | Hausdorff Distance | Hausdorff Distance 95 percentile | Average Symmetric Surface Distance

| Model - Class | 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 0.932 | 0.888 | 0.911 | 0.778 | 0.949 |
| 3D fullres   |       |       |       |       |       |
| 2D           | 0.909 | 0.887 | 0.881 | 0.705 | 0.924 |
| Ensemble ... |       |       |       |       |       |

## Hausdorff Distance [mm ] (100 and 95 percentile) per class -> use voxel spacing and 3D image 

| Model - Class | 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 11.35 \| 2.56 | 9.64 / 3.39 | 14.41 / 4.08 | 11.78 / 5.94 | 14.85 / 2.31 |
| 3D fullres   |       |       |       |       |       |
| 2D           | 11.19 / 3.00 | 11.00 / 2.97| 21.60 / 5.06  | 14.68 / 8.11  | 21.34 / 3.41 |
| Ensemble ... |       |       |       |       |       |

## Average Symmetric Surface Distance [mm ?] per class

| Model - Class | 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 0.72 | 0.99 | 1.01 | 1.60 | 0.71 |
| 3D fullres   |       |       |       |       |       |
| 2D           |       |       |       |       |       |
| Ensemble ... | 0.89  | 0.94  | 1.39  | 2.15  |  0.97 |