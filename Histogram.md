The histogram displays the distribution of intensities in a volume dataset:

[[images/histogram.png]]

The histogram widget always shows the histogram of the dataset currently selected in the [[Data Modalities]] list.
The transfer function used for displaying the dataset is overlaid over the histogram, and can be modified here.
It specifies to which color and transparency value each of the intensity values is mapped.
The color is specified by entering points (just click anywhere in the chart to add a new point) and selecting a color for it (for new points, you can choose a color after creating, for existing points, click on them once to change color).
In between points, colors are interpolated linearly.
The y-Axis of the transfer function specifies the opacity - moving a point lower on the chart increases its transparency (i.e., reduces its opacity), moving a point upwards reduces its transparency (i.e., increases its opacity).

The number of bins used for the histogram can be changed in the [program preferences](Core#preferences).

The chart has a context menu (access by right-clicking on it), through which you can access additional functionality such as deleting a point, or saving and loading transfer functions:

[[images/histogram-contextmenu.png]]

This functionality is also available via the histogram toolbar. Hover over the single items to get a short description of each functionality:

[[images/histogram-toolbar.png]]

Zooming in the histogram works via the mouse wheel:
- Turning the mouse wheel without any keys pressed zooms along the X axis. 
- When you hold the Alt key while turning the wheel, the chart zooms along the Y axis.