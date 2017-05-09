The core of open\_iA provides functionality for loading and displaying volumetric datasets in several [[file formats]].

An image is loaded into a child window of the program's main window.
open\_iA is using dock widgets for all of the views available for a child window.
The main functionality of the core is to provide a 3D rendering view for all loaded images, as well as axis-aligned slice views of volumes. In addition, open\_iA provides a view for showing the image histogram, in which also the transfer function used for display in the slicer views and the 3D renderer is configured. A profile plot view shows the image intensity along a selected profile line:

[[images/interface.png]]

Several general program preferences and display options for slicer and 3D renderer are available through the settings buttons labeled "P", "S" and "R" in the bottom toolbar:

[[images/settings.png]]

## Preferences
The red "P" button provides access to several program-wide settings such as:

* Whether logs should be written to a logfile (in addition to the console window, which is automatically opening when required and where messages are always shown). The name of the logfile is "debug.log", it is written to the working directory used for starting open\_iA (typically the directory where the executable resides).
* Whether results are shown in a new window (default: yes). If this is set to not checked, processing is performed "in place", that is, the existing window is reused and its image discarded after a filter is finished.
* How many bins the histogram uses (default: 2048).
* The size of the magic lens (can also be adapted via Ctrl + Mouse Wheel in the slicer windows) and the magic lens frame width
* Whether to use Compression for storing MetaImages (default: true), disable if you encounter problems when writing Meta Images (the compression is known to cause problems for file sizes > 4GB).

Widgets:
* [[3D Renderer]]
* [[2D Slicers]]


## Slicer settings
The yellow "S" button provides access to slicer settings (which are applied to the 3 axis-aligned slicer dockwidgets), such as:

* "Link Views" (default: false) - whether moving the mouse in the slicer should change the slicing plane in the other slice views
* "Show Position" (default: true) - whether the position in other slicers should be indicated with a green rectangle (note: currently does not work for images with a spacing below ~ 0.43).
* "Show Isolines" (default: false) - whether a number of isolines should be generated and shown (see also "Number of Isolines", "Min Isovalue", "Max Isovalue")
* "Linear Interpolation (default: true) - whether rendering should use linear interploation (less block artefacts, but picture can look blurry)
* "Number of Isolines" (default: 5) - how many iso lines should be shown if that feature is turned on (see "Show Isolines).
* "Min Isovalue" (default: 20000) - minimum iso value for isolines feature (see "Show Isolines")
* "Max Isovalue" (default: 40000) - maximum iso value for isolines feature (see "Show Isolines")
* "Snake Slices"
* "Link MDIs" (default: false) - whether to highlight the position in the current slicer also in the other open files.

## Key commands

When the slicer is highlighted (click on it once to highlight it), these key commands are available:
* 'r' resets the view

## Customize Interface

You can enable or disable any of the views through the right-click-menu of any view's title bar:

[[images/dockwidgets_customize.png]]

## Extend open\_iA

open\_iA can be extended through modules.
A collection of default modules is included in open\_iA.
Such modules can provide [[Filters]] for Image processing tasks,
while task-centric modules are provided in modules providing [[Tools]].
You can easily extend open\_iA by [[writing your own modules|Development]].