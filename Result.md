# Notes

Each model is trained with 5 folds.
Here are the dimensions of our NIfTI images : 

| Image dimensions | 384 px  | 384 px  | 180 px  |
|--------------|-------|-------|-------|
| Image spacing | 0.6875 mm   |  0.6875 mm    |  0.6875 mm    |

We are working with isotropic voxel dimensions

The different metrics are calculated using a tool coming along the nnUNet framework based upon medpy.

## Test evaluation

- Each cell contains 4 metrics: DSC | HD | HD95 | ASSD
    - DSC: Dice Score
    - HD: Hausdorff Distance [mm]
    - HD95: Hausdorff Distance 95 percentile [mm]
    - ASSD: Average Symmetric Surface Distance [mm]

## Dice Score

| Model - Class| 1     | 2     | 3     | 4     | 5     |
|--------------|-------|-------|-------|-------|-------|
| 3D cascade   | 0.932 | 0.888 | 0.911 | 0.778 | 0.949 |
| 3D fullres   | 0.942 | 0.911 | 0.922 | 0.779 | 0.961 |
| 2D           | 0.909 | 0.887 | 0.881 | 0.705 | 0.924 |
| 2D - RMS prop| 0.906 | 0.881 | 0.878 | 0.711 | 0.919 |
| TransUNet2D  | 0.909 | 0.882 | 0.879 | 0.692 | 0.921 |
| TransUNet3D  | 0.932 | 0.893 | 0.912 | 0.774 | 0.946 |
| Ensemble ... |       |       |       |       |       |

## Hausdorff Distance [mm] (100 and 95 percentile) 

| Model - Class | 1             | 2             | 3             | 4             | 5             |
|---------------|---------------|---------------|---------------|---------------|---------------|
| 3D cascade    | 11.35 \| 2.56 | 9.64 \| 3.39  | 14.41 \| 4.08 | 11.78 \| 5.94 | 14.85 \| 2.31 |
| 3D fullres    | 09.17 \| 1.93 | 8.07 \| 2.47  | 10.02 \| 3.54 | 12.83 \| 06.68| 08.93 \| 01.63|     
| 2D            | 11.19 \| 3.00 | 11.00 \| 2.97 | 21.60 \| 5.06 | 14.68 \| 8.11 | 21.34 \| 3.41 |
| 2D - RMS prop | 19.59 \| 3.29 | 13.27 \| 3.75 | 28.12 \| 6.82 | 16.62 \| 8.60 | 54.40 \| 5.56 |
| TransUNet2D   | 14.98 \| 3.42 | 8.25  \| 3.21 | 15.70 \| 5.61 | 16.53 \| 8.72 | 20.42 \| 3.57 |
| TransUNet3D   | 12.23 \| 2.61 | 9.78  \| 3.42 | 14.39 \| 4.08 | 14.45 \| 7.31 | 14.59 \| 2.41 |
| Ensemble ...  |               |               |               |               |               |