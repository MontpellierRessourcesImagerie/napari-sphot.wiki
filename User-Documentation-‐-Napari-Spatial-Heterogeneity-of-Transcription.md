The plugin allows to segment nuclei and detect spots in images and to analyze the spatial distribution of the spots within the nuclei.


# Usage

** Attention: For now the images must be isotropic, i.e. the voxel size must be the same in all dimensions **

## Pre-Processing with FIJI

Split the channels of the image and save them to individual files.

### Bleach Correction

The difference in signal intensity at different depths in the sample (i.e. z-slices in the image stack), can make the segmentation of the nuclei and the detection of the spots more difficult. You can use the FIJI-plugin [Bleach Correction](https://github.com/fiji/CorrectBleach/tree/CorrectBleach_-2.1.0) to correct this, by pretending the z-slices to be time-points.

### Make the stack isotropic

If your images are not isotropic, you need to make them isotropic before doing the analysis. Make sure the voxel size is correctly set under ``Image>Properties``. You need to have [TransformJ](https://imagej.net/plugins/transformj) installed. Download the script [make_isotropic.py](https://raw.githubusercontent.com/MontpellierRessourcesImagerie/imagej_macros_and_scripts/refs/heads/master/volker/scripts/make_isotropic.py). Open an image and run the script from FIJI's script editor. Save the result image.

## Analysis in napari

Open napari and open the channels of the image you want to analyze. You can open an image by dragging it onto the main area of the napari viewer. The channels should contain one channel with a staining of the nuclei and at least one image with the transcription factors. 

Use the "toggle 2D/3D"-button (ctrl+Y) to switch napari to 3D mode. The first step is to reset the voxel size in napari. From the menu ``Plugins`` open the ``Scale Tool``. Enter the voxel size for each dimension and the unit and press the ``Apply to all``-button. You might want to press the ``Reset View``-button (ctrl+R) afterwards.

<img width="959" height="549" alt="image" src="https://github.com/user-attachments/assets/a48a4711-7bf9-46a2-bbbd-96c8f318dc9d" />


