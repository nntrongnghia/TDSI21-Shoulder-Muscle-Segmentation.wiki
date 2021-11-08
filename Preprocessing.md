## crop training cases to their non-zero region
## extract dataset fingerprint
### image-size (number of voxel per spatial dimension) before and after cropping

'original_size_of_raw_data':array([180, 384, 384]) ----->  'size_after_cropping':(180, 384, 384)

Donc pas de cropping pour nos données

### image spacing (physical size of voxels)

'original_spacing':array([0.66666669, 0.6875    , 0.6875    ])

Comment il récupère ces données ?

### modalities (read from metadata) -> [LINK](https://github.com/nntrongnghia/TDSI21-Shoulder-Muscle-Segmentation/blob/273f02f1b0beefb28a7f295b938564c40a1ecf4b/nnunet/experiment_planning/nnUNet_plan_and_preprocess.py#L138)

Récupéré directement depuis le JSON
### number of classes for all images
### total number of training cases
### mean and s.d. as well as 0.5 and 99.5 percentiles of the intensity values in the foreground regions, that is, the voxels belonging to any of the class labels, computed over all training cases
