Up to [Core widgets](Core#widgets).

The dataset list shows all datasets loaded in the current window.
Like any other core widget, it can be enabled or disabled and arranged freely within the window, based on personal preference.
It allows loading additional datasets, and removing currently loaded datasets from display:

[[images/dataset-list.png]]

The icons next the base filename of each each entry in the list indicate (and control through also being toggle-able buttons),
whether various **Views** of the dataset are shown or not; which views are available depends on the dataset type. For a volume dataset as shown in the screenshot above, all options are available, and they control (in order they are shown from left to right):

  - Whether the dataset is shown in the 3D renderer
  - Whether its bounding box is shown in the 3D renderer
  - Whether this dataset is shown in the 3D magic lens (if it is enabled) - the magic lens needs to be enabled separately via a toolbar button with same icon
  - Whether the dataset is cut at the positions of the axis-aligned slicers (Available only for volumes)
  - Whether this dataset is movable (in dataset move mode; there is again a toolbar icon available which enables this mode)
  - Whether the dataset is shown in the 2D slicer (Available only for volumes)
  - Whether the histogram chart is shown for this dataset (Available only for volumes)
  - Whether the profile plot is shown for this dataset (Available only for volumes)
  - If ImNDT module is available: Whether this dataset is shown in VR (enabling the first dataset for this directly starts the VR mode, disabling it for the last remaining dataset shuts down VR mode)

A reference to all the datasets currently shown in this widget are stored when you choose the "Save Project" option from the file menu.

Two dataset **Actions** are available: With the red trash bin icon, you can remove a dataset from this list and from display (to add datasets to the list, choose "Open Dataset" in the "File" menu).
When pressing the button with the pencil icon, a dialog appears with which you can modify several aspects of the dataset:

[[images/dataset-properties.png]]

You can change the displayed name, the position, orientation and spacing of the dataset.
In addition, you can change several aspects about the rendering of the dataset (e.g., number of histogram bins, lighting parameters, renderer type and sample distance etc.); which parameters exactly are available is depending on the type of dataset.
The dialog also shows the full file name in the edit box on top.