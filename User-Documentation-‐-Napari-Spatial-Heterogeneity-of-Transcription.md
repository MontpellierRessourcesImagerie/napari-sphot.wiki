The plugin allows to segment nuclei and detect spots in images and to analyze the spatial distribution of the spots within the nuclei.


# Usage

** Attention: For now the images must be isotropic, i.e. the voxel size must be the same in all dimensions **

## Pre-Processing with FIJI

### Bleach Correction

The difference in signal intensity at different depths in the sample (i.e. z-slices in the image stack), can make the segmentation of the nuclei and the detection of the spots more difficult. You can use the FIJI-plugin [Bleach Correction](https://github.com/fiji/CorrectBleach/tree/CorrectBleach_-2.1.0) to correct this, by pretending the z-slices to be time-points.

### Make the stack isotropic