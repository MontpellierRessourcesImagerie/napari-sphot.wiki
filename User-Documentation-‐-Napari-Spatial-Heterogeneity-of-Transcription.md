The plugin allows to segment nuclei and detect spots in images and to analyze the spatial distribution of the spots within the nuclei.


# Usage

** Attention: For now the images must be isotropic, i.e. the voxel size must be the same in all dimensions **

## Pre-Processing with FIJI

Split the channels of the image and save them to individual files.

### Bleach Correction

The difference in signal intensity at different depths in the sample (i.e. z-slices in the image stack), can make the segmentation of the nuclei and the detection of the spots more difficult. You can use the FIJI-plugin [Bleach Correction](https://github.com/fiji/CorrectBleach/tree/CorrectBleach_-2.1.0) to correct this, by pretending the z-slices to be time-points.

### Make the stack isotropic

If your images are not isotropic, you need to make them isotropic before doing the analysis. Make sure the voxel size is correctly set under ``Image>Properties``. You need to have [TransformJ](https://imagej.net/plugins/transformj) installed. Download the script [make_isotropic.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/refs/heads/master/volker/scripts/make_isotropic.py). Open an image and run the script from FIJI's script editor. Save the result image.