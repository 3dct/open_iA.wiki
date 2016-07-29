The core of open\_iA provides functionality for loading and displaying volumetric datasets.

Supported file formats include:
* Meta Image (vtk / itk)
* .raw files
* DICOM
* .png/.tiff/.bmp images and stacks of such images

An image is loaded into a child window of the program's main window.
open\_iA is using dock widgets for all of the views available for a child window.
You can enable or disable any of the views through the right-click-menu of any view's title bar.

The main functionality of the core is to provide a 3D rendering view for all loaded images, as well as axis-aligned slice views of volumes.

In addition, open\_iA provides a view for showing the image histogram, in which also the transfer function used for display in the slicer views and the 3D renderer is configured.

A profile plot view shows the image intensity along a selected profile line.

Several display options for slicer and 3D renderer are available through the settings buttons labeled "S" and "R" in the bottom toolbar.

open\_iA can be extended through modules.
A collection of default modules is included in open\_iA.
Such modules can provide [[Filters]] for Image processing tasks,
while task-centric modules are provided in modules providing [[Tools]].
You can easily extend open\_iA by [[writing your own modules|Development]].