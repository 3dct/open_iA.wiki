This document describes how to compute a labeled volume and object characteristics, as required by [[FeatureScout]].

FeatureScout requires at least a .csv file describing the characteristics of the analyzed objects; optionally, along with a labelled image.
If only the .csv file is available, only the model-based visualizations (cylinder, ellipse) can be used in FeatureScout.

The [[MObjects]] feature as well as the labeled objects visualization require a labeled volume. Such a labeled volume needs to fulfill the following requirements:
1. It must contain only values between 0 and your number of objects,
2. A value of 0 indicates that there is no object at this position,
3. Values higher than 0 indicate that at that voxel position, there is an object with that given number; i.e., all voxels belonging to an object need to contain the number representing its object number.
4. The mapping from a line in the .csv to an object in the labeled volume happens with the help of this number: The line in the .csv is the ID, which needs to match the number used for labeling the object in the volume.

You can use many image processing tools to create such a labeled volume as described above; here, we describe how you can create a labeled volume with open\_iA for a pore dataset; the raw data will be provided soon with the next open\_iA release as part of the test datasets.

- First, we use a filter resulting in a binary mask, indicating where the objects are situated. We assume that the analyzed datasets has a good contrast between objects and other materials, where the "Binary thresholding" filter is suitable (Filter -> Segmentation -> Global Segmentation)
 
    - Set the lower and upper threshold such that for being "inside"
	- After this step, you get a binary labeled volume (where all voxels where there is an "object" are marked with 1, and all others with 0).
	- In case you have an image with worse contrast, you can play around with many other filters that open\_iA provides in the Filter -> Segmentation section.

- On the binary mask, use a "Connected Components" filter (Filters -> Connected Components) to get individual numbers for each object:
 
  After this step, each object will have its own "number".

- We then typically use a "Relabel Components" filter (Filters -> Connected Components) to close any eventual "holes" in the sequential numbering, and to (optionally) filter out objects under a certain minimum size.

- After the filter, the objects (i.e., the according numbers assigned to them) will now be sorted in decreasing order of their size (=number of voxels).

- Save the relabeled image (File -> Save As, while the respective sub-window is in focus). You can save it for example in the default-selected "Meta Image" file format, and specify a file with an ".mhd" ending – this .mhd file is a "descriptor" for the also created, linked .raw or .zraw file in the same directory (so that you don't have to specify the raw file parameters anymore).

- We can now compute characteristics (such as position, length, orientation) of each object, and generate a .csv file with these characteristics per object. Choose Filters -> Feature Characteristics -> Calculate Feature Characteristics. The "basic" options are typically enough (i.e., no need to check any additional checkboxes, as shown below), but make sure to choose a valid file path for the output .csv file, so that you will find again later:

- The files created in the previous steps can be loaded in FeatureScout to analyze the characteristics distributions in more detail.