1. crop training cases to their non-zero region
2. extract dataset fingerprint
2.1. image-size (number of voxel per spatial dimension) before and after cropping
* * image spacing (physical size of voxels)
* * modalities (read from metadata)
* * number of classes for all images
* * total number of training cases
* * mean and s.d. as well as 0.5 and 99.5 percentiles of the intensity values in the foreground regions, that is, the voxels belonging to any of the class labels, computed over all training cases
