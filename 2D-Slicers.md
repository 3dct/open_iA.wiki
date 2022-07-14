In a standard setup, there are three slicer widgets shown, each shows an axis-aligned cut through the loaded dataset, along a specified and changeable slice number.
Use the scrollbar on the right or the spin box on the upper left to change the slice currently shown.
You can zoom in and out via the mouse wheel, and pan the view around (i.e., move the dataset) by pressing Shift + dragging the mouse.
On the bottom you will see a scale of the distances (in the units specified in the image). On the right side there is a bar visualizing the intensity range of the image and the associated color values (as specified via the transfer function that is adaptable through the [[Histogram]]).

On the top right, a button bar is available:

[[images/slicer-topbar.png]]

The first button stores a movie of scrolling through the whole range of slices in this widget. The second button stores a screenshot of this widget, the third saves an image stack of all slicers. The rightmost button enlarges the slicer widget to take up all the space in the current window.

## Settings
[[images/slicer-settings.png]]

The yellow "S" button in the toolbar provides access to slicer settings (which are applied to the 3 axis-aligned slicer widgets), such as:

* *Link Views* (default: false) - whether moving the mouse in the slicer should change the slicing plane in the other slice views. The current mouse position is also indicated in the other slicers, if "Show Position" (see below) is checked.
* *Show Position* (default: true) - whether the position in other slicers should be indicated with a green rectangle.
* *Show Isolines* (default: false) - whether a number of isolines should be generated and shown (see also "Number of Isolines", "Min Isovalue", "Max Isovalue")
* *Linear Interpolation* (default: true) - whether rendering should use linear interploation (less block artefacts, but picture can look blurry)
* *Adjust Window/Level via Mouse Click+Drag* - whether window and level should be adjustable by clicking and dragging the mouse left/right / up/down. See also Click+Drag options in the context menu below.
* *Number of Isolines* (default: 5) - how many iso lines should be shown if that feature is turned on (see "Show Isolines).
* *Min Isovalue* (default: 20000) - minimum iso value for isolines feature (see "Show Isolines")
* *Max Isovalue* (default: 40000) - maximum iso value for isolines feature (see "Show Isolines")
* *Snake Slices* (default: 100) - option for the snake slicer mode (currently disabled)
* *Link MDIs* (default: false) - whether to highlight the position in the current slicer also in the other open files. If this option is selected, and you move the mouse in the slicer widget, the current position will be highlighted in all other open windows, and in the tooltip you will see the data values of the other windows.
* *Mouse Cursor Types* (default: Crosshair default) - selects the color and style (thin/thick) of the mouse cursor when it's over one of the slicer windows.
* *Show Axes Caption* (default: false) - show a textual caption for the slice axes (X / Y / Z)
* *Tooltip Font Size (pt)* (default: 12pt) - the font size of the tooltip in the slicer (in point unit)
* *Show Tooltip* - whether a tooltip should be shown in the slicers at mouse position (with the current position + data value(s) at that position)
* *Background Color (YZ|XZ|XY) Slicer* (default: empty) - enables setting custom background colors for each slicer window. If left empty, the default background colors (YZ: rgb(0.2, 0.2, 0.2), XY: rgb(0.3, 0.3, 0.3), XZ: rgb(0.6, 0.6, 0.6) will be used.

## Key Commands

When the slicer is highlighted (click on it once to highlight it), these key commands are available:
* 'r' resets the view
* 'm' enables a measurement mode. The position under the mouse cursor when pressing 'm' is considered as the starting point. Any further mouse movement causes a line and a circle to be drawn to the current mouse curser, and the tooltip displays the distance from the starting point to the current location. Pressing the Escape key terminates the measurement mode.
* 'o' enables the fisheye lens. While this is enabled, the region around the mouse cursor will be enlarged, while the rest of the image will be shrinked. You can use the keys '+' and '-' to increase/decrease the fisheye lens size, and the key combination Ctrl+'+'/Ctrl+'-' to increase/decrease the magnification effect.
* 's' starts the "snake slicer" mode (currently disabled)

## Context Menu

The context menu provides quick access to some settings:
[[images/slicer_contextmenu.png]]

With the first two options, you can quickly enable/disable linear interpolation and tooltips (only for the current slicer widget, this individual setting will be changed back to the window's overall settings if you change the [[slicer settings|2D-Slicers#settings]] as explained above).

The next three entries enable configuring treatment of Mouse Click+Drag operations. By default, this interaction is disabled (Click+Drag: disabled). With  "Click+Drag: Set Transfer Function for Region", you can define a region of interest; after releasing the mouse button, the transfer function will be adapted to the data values inside of the defined region: the minimum intensity value in the dataset as a whole to the minimum intensity value in the selected region is set to color black, and opacity 0%, and the maximum value in the region up to the maximum value is set to white, opacity 100%.
With "Click+Drag: Adjust Window/Level", you enable the same mode as with the "Adjust Window/Level via Mouse Click+Drag" setting in the slicer settings above.

The final two options enable the Fisheye Lens (also enabled via 'o' key, see [[Key Commands|2D-Slicers#key-commands]] above) and the Magic Lens (see below).

## Magic Lens

Enabled via context menu or toolbar, the magic lens allows viewing multiple modalities overlaid on top of each other:

[[images/slicer_magiclens.png]]

The size of the lens can be modified via Ctrl+Mousewheel, the modality can be switched by Shift+Mousewheel, or by clicking a modality in the "data" window. The transparency of the magic lens overlay can be controlled via Alt+Mousewheel (transparency for the whole data, independent of the intensity; this is combined with the opacity from the transfer function for final transparency).