## crop training cases to their non-zero region
## extract dataset fingerprint
* image-size (number of voxel per spatial dimension) before and after cropping
* image spacing (physical size of voxels)
* modalities (read from metadata) -> [LINK](https://github.com/nntrongnghia/TDSI21-Shoulder-Muscle-Segmentation/blob/273f02f1b0beefb28a7f295b938564c40a1ecf4b/nnunet/experiment_planning/nnUNet_plan_and_preprocess.py#L138)
* number of classes for all images
* total number of training cases
* mean and s.d. as well as 0.5 and 99.5 percentiles of the intensity values in the foreground regions, that is, the voxels belonging to any of the class labels, computed over all training cases
