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

### Nuclei Segmentation

Depending on the nuclei image, you might want to run a median filter before running the segmentation. Close the ``Scale Tool`` and open the ``Spatial Heterogeneity of Transcription``-plugin from the plugins-menu. On the left side of the viewer, select the nuclei-layer in the layer list. Set the radius of the filter in pixel and press the ``Median Filter``-button.

<img width="1252" height="891" alt="image" src="https://github.com/user-attachments/assets/fb624494-57ef-420f-9f5f-d502bdeb611b" />

[Cellpose 3D]() will be used to segment the nuclei. The algorithm needs input images in which the nuclei have a similar diameter to the nuclei used during the training. To eventually correct the size of the nuclei, the user must provide an estimation of the diameter of the nuclei. Press the options-button next to the ``Segment Image``-button, set the diameter and press ``OK``.

<img width="374" height="212" alt="image" src="https://github.com/user-attachments/assets/9acad5f1-ec3b-479b-ac59-5b17c57b6e19" />

The segmentation options are:

 * ``Diameter``: The diameter of the nuclei in pixel
 * ``Cellprob Threshold``: [Decrease this threshold if cellpose is not returning as many labels as you'd expect. Similarly, increase this threshold if cellpose is returning too many labels particularly from dim areas.](https://github.com/MouseLand/cellpose/blob/main/docs/settings.rst#cellprob-threshold)
 * ``Flow Threshold``: [The flow_threshold parameter is the maximum allowed error of the flows for each mask.](https://github.com/MouseLand/cellpose/blob/main/docs/settings.rst#flow-threshold)
 * ``Min. Size``: Objects smaller than min. size are removed.
 * ``Remove Edge``: Objects touching the edges of the image in x, y or z are removed.

If you select the ``Labels`` layer and hoover the mouse pointer over a label in the image, you can see its number in the lower left corner of the viewer window. Enter the numbers of the labels you want to keep into the ``Keep labels``-input-field and press the `Keep labels`-button. You obtain a new layer containing only the selected labels.

<img width="1343" height="891" alt="image" src="https://github.com/user-attachments/assets/3e590a7d-9ff4-490b-a254-7dd131ae2ca5" />
