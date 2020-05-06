open\_iA provides several filters for image processing, for example:
* Smoothing
* Morphology Filters
* Edge Detection
* Resampling

These filters are available via the "Filters" menu entry. Most image processing filters are implemented in the [CommonImageFilters module](https://github.com/3dct/open_iA/tree/master/modules/CommonImageFilters).

All these filters either modify the currently open image, or create a new child window containing the modified image. Via the preferences (red "P" in the toolbar on the bottom) the desired behavior can be configured (Checkbox "Results in new window").

The first thing that comes up when selecting any filter from the Filters menu is their parameter input dialog. In this dialog, for most filters you will find a detailed description on how to parameterize them and what input they require.