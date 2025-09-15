# Napari - Spatial Heterogeneity of Transcription

The plugin allows to segment nuclei and detect spots in images and to analyze the spatial distribution of the spots within the nuclei.


# Usage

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

### Spot Detection

For the spot detection the [Big-FISH](https://big-fish.readthedocs.io/en/stable/#big-fish)-software is used. Depending on your image, it can be useful to first do a background subtraction. The background subtraction subtracts a blurred variant of the image from the original image. You need to provide the sigma in xy and z for the Gaussian-filter. Select the spot-layer and press the ``Subtract Background``-button. You will obtain a new layer in which the background is removed.

<img width="662" height="362" alt="image" src="https://github.com/user-attachments/assets/af77126a-5615-414a-8e39-ecbec9aa1af6" />

You need to set the options for the spot detection. Press the options-button next to the ``Detect Spots``-button.

<img width="369" height="332" alt="image" src="https://github.com/user-attachments/assets/6f071ff1-59b7-4af3-88c5-5e34bdaafcaa" />

 * ``Threshold``: A threshold to discriminate relevant spots from noisy blobs
 * ``Radius xy``: The radius of the spots in the xy-plane
 * ``Radius z``: The radius of the spots in z
 * ``Remove Duplicates``: Remove potential duplicate coordinates for the same spots (possibly slow)
 * ``Decompose Dense``: If selected an average spot is computed and dense regions are divided into multiple spots, by fitting the maximum spots as often as possible.
 * ``Alpha, Beta and Gamma``: [Parameters for the decomposition](https://big-fish.readthedocs.io/en/stable/detection/dense.html#bigfish.detection.decompose_dense).
 * ``Display Avg. Spot``: If selected an image of the average spot will displayed.
 
Select the spots-layer and press the ``Detect Spots``-button. A "points"-layer indicating the detected spots will be added to the layers-list. By selecting the points layer and pressing ctrl+a to select all points, you can change the way point are displayed, especially their size. Press ctrl+a again to deselect the points.

<img width="907" height="540" alt="image" src="https://github.com/user-attachments/assets/da25c2f8-333e-4881-900c-ef4ed93274d9" />

### Spatial Statistics

This section of the plugin allow to calculate different distance distributions and to compare them with those of random points within a nucleus. Select the points and the labels layer and enter the number of the layer for which you want to calculate one of the functions.

The F-Function is the so called empty-space function. The distances are calculated from random points in the background to their nearest neighbor in the spots population. The G-Function uses nearest neighbor distances between spots. And the H-Function uses all distances between spots. If the f-function of the spots is below the envelope of from the random distribution, the spots are clustered. The same holds if the function is above the envelope for the G- and H-Functions.

Note that, if the decomposition has found dense regions and decomposed them, the spot population will be clustered.

<img width="849" height="453" alt="image" src="https://github.com/user-attachments/assets/1442850b-43c4-448f-a450-7e0360771435" />

### Measurements 

The ``Measure``-button will measure a number of features of the spot-distributions per nucleus and display the results in a table.

<img width="920" height="148" alt="image" src="https://github.com/user-attachments/assets/14e92e43-b9b4-4b27-9ecb-cb4538142d63" />

The measurements are:

 * ``label``: The number of the label of the nucleus measured
 * ``nucleus_volume``: The volume of the nucleus
 * ``spots``: The number of spots within the nucleus
 * ``min_nn_dist``: The minimum nearest neighbor distance
 * ``mean_nn_dist``: The average nearest neighbor distance
 * ``std_dev_nn_dist``: The standard deviation of the mean nearest neighbor distances within the nucleus
 * ``median_nn_dist``: The median of the nearest neighbor distances within the nucleus
 * ``max_nn_dist``: The maximum nearest neighbor distance within the nucleus
 * ``hull_volume``: The volume of the convex-hull of the points within the nucleus
 * ``hull_area``: The surface area of the convex-hull of the points within the nucleus
 * ``hull_vertices``: The number of vertices of the convex-hull. The vertices are the points that are connected by tetrahedrons to form the hull.
 * ``hull_simplices``: The number of tetrahedrons forming the hull. 
 * ``bb_depth``: The diameter of the bounding box of the points along the z-axis
 * ``bb_height``: The diameter of the bounding box of the points along the y-axis
 * ``bb_width``: The diameter of the bounding box of the points along the x-axis
 * ``min_delaunay_vol``: The minimum volume of the cells formed by the Delaunay tessellation
 * ``mean_delaunay_vol``: The average volume of the cells formed by the Delaunay tessellation
 * ``std_dev_delaunay_vol``: The standard deviation of the volumes of the cells formed by the Delaunay tessellation
 * ``median_delaunay_vol``: The median value of the volumes of the cells formed by the Delaunay tessellation
 * ``max_delaunay_vol``: The maximum value of the volumes of the cells formed by the Delaunay tessellation
 * ``base unit``: The base unit of the measurements
 * ``image``: The name of the image
 * ``folder``: The folder containing the image

The ``Convex Hull``, ``Delaunay`` and ``Voronoi`` buttons, will display the convex hull and the delaunay and voronoi tessellations of the points in the nucleus with the selected label.

<img width="426" height="509" alt="image" src="https://github.com/user-attachments/assets/a45e3e6f-ad19-4a58-b119-f5fe20b66710" />

### Cross-Correlation and Auto-Correlation

In this section of the tool you can crop spot images by the bounding box of a nucleus and calculate the cross-correlation between the cropped images. Select a label-layer, a spots-image and the label for which you want to crop the spots-image. Press the ``Crop``-button. A layer with the cropped image will be added. To calculate the correlation, select the two (cropped) input images in the fields ``Image A`` and ``Image B``. Image A will be padded and the correlation between the two images will be computed. You can choose between a number of padding modes. To calculate the auto-correlation of an image, select the same cropped image as ``Image A`` and ``Image B``. 

<img width="362" height="247" alt="image" src="https://github.com/user-attachments/assets/16320474-c0b2-4e5c-ab77-479e35442b2a" />


An image showing the correlation will be displayed. A plot showing the average correlation by radius, of the correlation in a sphere with the given radius, is also displayed. The correlation is the normalized cross correlation (ncc) with values between -1 and 1.

<img width="611" height="452" alt="image" src="https://github.com/user-attachments/assets/3b7c68a4-5f8e-4e4f-88aa-35e9cdaf736a" />

### Distance from Centroid and Density by radius

<img width="331" height="152" alt="image" src="https://github.com/user-attachments/assets/9fe155e5-7f48-4d52-b39b-53941cb9b9a1" />

Select the point-layer and the labels layer containing the spots and the labels of the nuclei. Enter the label of the nucleus on which you want to work. 

#### Distances

Press the ``Distances``-button to calculate the distances of the spots to the centroid of the nucleus. A table with the distances per nucleus will be displayed.

<img width="693" height="263" alt="image" src="https://github.com/user-attachments/assets/f64de317-5c3a-4211-a34e-f0a8b40cd163" />

#### Density

For the selected nucleus, a plot of the density of the spots is displayed. The density is measured in a sphere around the centroid of the nucleus. For the volume the intersection of the nucleus with the sphere is used.

<img width="372" height="417" alt="image" src="https://github.com/user-attachments/assets/81e92a0e-179a-426c-ab59-3e879bcd5cca" />

#### Density X, Density Y, Density Z

The nucleus is oriented parallel to the image axes. The density is measured in a radius around the centroid. The volume is the volume of the intersection of the mask of the nucleus and a Cuboid around the centroid. The cuboid goes from centroid-radius to centroid+radius on the axis (y, z or x) and over the whole mask in the other dimensions.

<img width="450" height="425" alt="image" src="https://github.com/user-attachments/assets/4f417a52-bad8-464f-8336-8e33f7a9329b" />
<img width="446" height="422" alt="image" src="https://github.com/user-attachments/assets/f6b264c2-0dee-4bd6-8a82-08e77a9f547b" />
<img width="450" height="425" alt="image" src="https://github.com/user-attachments/assets/b98d8136-1f39-4d5d-af72-b13629e716fa" />

