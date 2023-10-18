Up to [Core widgets](Core#widgets).

The histogram displays the distribution of intensities in a volume dataset:

[[images/histogram.png]]

The histogram widget always display the histogram of the dataset currently selected in the [[Data Modalities]] list. The name of the currently displayed modality is also shown in the x axis caption of the histogram. The number of bins used for the histogram can be changed in the [program preferences](Core#preferences). The transfer function used for displaying the dataset is overlaid over the histogram. The transfer function specifies to which color and transparency value each of the intensity values is mapped. Color is specified by the points; the opacity is specified by the height of a point (the lower it is on the y-Axis, the more transparent, the higher, the more opaque). In between points, colors and opacity are interpolated linearly.

Possible interactions in the histogram:
- Zooming in the histogram works via the mouse wheel:
  - Turning the mouse wheel without any keys pressed zooms along the X axis. 
  - When you hold the Alt key while turning the wheel, the chart zooms along the Y axis. 
- When zoomed in, you can pan (i.e. move the histogram content sideways) by pressing the "Shift" key and dragging with the mouse
- Mouse clicks and drags without any modifier keys change the transfer function. Click anywhere in the chart to add a new point, you will be prompted for a color for it. Select a point by clicking on it (the selected point is displayed with an enlarged radius). To change the color of an existing point, either double-click on it, or select and choose "Change color" from the context menu. Move points higher or lower to change their opacity.
- In addition, there is a context menu available on right click, through which you can access additional functionality such as deleting a point, or saving and loading the transfer function:

[[images/histogram-contextmenu.png]]

This functionality is also available via the histogram toolbar. Hover over the single items to get a short description of each functionality:

[[images/histogram-toolbar.png]]