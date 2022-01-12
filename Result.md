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

# RMS PROP

'/local/cnicol03/nnUNet/nnUNet_raw_data_base/nnUNet_raw_data/Task500_Epaule/labelsTs/epaule_038.nii.gz')])]), ('mean', OrderedDict([('1', OrderedDict([('Accuracy', 0.997526060504678), ('Dice', 0.9055643804599047), ('False Discovery Rate', 0.07458618366964223), ('False Negative Rate', 0.11174871023966382), ('False Omission Rate', 0.0014853143730221366), ('False Positive Rate', 0.0010249409728548264), ('Jaccard', 0.8308891269301897), ('Negative Predictive Value', 0.9985146856269779), ('Precision', 0.9254138163303578), ('Recall', 0.8882512897603363), ('Total Positives Reference', 391126.9), ('Total Positives Test', 379027.6), ('True Negative Rate', 0.9989750590271452), ('Hausdorff Distance', 19.593397018482175), ('Hausdorff Distance 95', 3.286096596904821), ('Avg. Symmetric Surface Distance', 0.9481031181666543)])), 

('2', OrderedDict([('Accuracy', 0.9985782161759742), ('Dice', 0.8807300527483412), ('False Discovery Rate', 0.1254398401528448), ('False Negative Rate', 0.11125124533808942), ('False Omission Rate', 0.0007019199651361239), ('False Positive Rate', 0.0007291655951130016), ('Jaccard', 0.787981720937825), ('Negative Predictive Value', 0.9992980800348639), ('Precision', 0.8745601598471552), ('Recall', 0.8887487546619106), ('Total Positives Reference', 165030.0), ('Total Positives Test', 165758.7), ('True Negative Rate', 0.999270834404887), ('Hausdorff Distance', 13.266299270536688), ('Hausdorff Distance 95', 3.7504463902514322), ('Avg. Symmetric Surface Distance', 1.0983005008957756)]))

('3', OrderedDict([('Accuracy', 0.9969416413483796), ('Dice', 0.8776618687883617), ('False Discovery Rate', 0.11441700057336565), ('False Negative Rate', 0.12630048755205805), ('False Omission Rate', 0.001697874505252098), ('False Positive Rate', 0.0014025404555633725), ('Jaccard', 0.7868848110253718), ('Negative Predictive Value', 0.998302125494748), ('Precision', 0.8855829994266342), ('Recall', 0.8736995124479419), ('Total Positives Reference', 362937.8), ('Total Positives Test', 355242.4), ('True Negative Rate', 0.9985974595444367), ('Hausdorff Distance', 28.12033701857664), ('Hausdorff Distance 95', 6.816613861752522), ('Avg. Symmetric Surface Distance', 1.5949681292183242)])), 


('4', OrderedDict([('Accuracy', 0.9983278062608505), ('Dice', 0.7114204715510926), ('False Discovery Rate', 0.2513330804761423), ('False Negative Rate', 0.27770044793776744), ('False Omission Rate', 0.0009368121341575622), ('False Positive Rate', 0.0007401083485248817), ('Jaccard', 0.5725834387441473), ('Negative Predictive Value', 0.9990631878658425), ('Precision', 0.7486669195238578), ('Recall', 0.7222995520622326), ('Total Positives Reference', 83689.3), ('Total Positives Test', 78474.6), ('True Negative Rate', 0.9992598916514751), ('Hausdorff Distance', 16.62219766578855), ('Hausdorff Distance 95', 8.595606365196119), ('Avg. Symmetric Surface Distance', 2.47352131568804)])), 

('5', OrderedDict([('Accuracy', 0.9951410401897667), ('Dice', 0.9193457330028313), ('False Discovery Rate', 0.07113513922636305), ('False Negative Rate', 0.08783087859399348), ('False Omission Rate', 0.0029513050739267605), ('False Positive Rate', 0.0020675021552063466), ('Jaccard', 0.853256970484831), ('Negative Predictive Value', 0.9970486949260732), ('Precision', 0.928864860773637), ('Recall', 0.9121691214060066), ('Total Positives Reference', 871245.8), ('Total Positives Test', 848640.1), ('True Negative Rate', 0.9979324978447937), ('Hausdorff Distance', 54.39540668933595), ('Hausdorff Distance 95', 5.558566464089193), ('Avg. Symmetric Surface Distance', 1.5293263648510589)]))]))])