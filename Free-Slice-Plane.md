Enabling this tool places a free slice plane in the 3D renderer, which is freely transformable - it can be moved, shifted, and rotated freely:

![Free slice plane in 3D view](https://github.com/user-attachments/assets/6bedaa33-6066-4205-8a59-5a9a292c2acd)

The cut through the dataset at the slice plane's position is shown in a separate window:

![Slice of the dataset at position determined by free slice plane](https://github.com/user-attachments/assets/162f910c-3734-4140-9212-c9c31b242468)

This view is initially created next to the XY slicer widget; if it currently isn't shown, please [look at how to control widget visibility](https://github.com/3dct/open_iA/wiki/Core#widgets).

Controls:

  - *Dragging* with left mouse button down anywhere on the plane itself moves the plane around
  - *Ctrl+Dragging* with left mouse button down anywhere on the plane itself rotates the plane around the normal, keeping its normal fixed
  - *Dragging* with left mouse button on the arrow below or above the plane changes the orientation of the plane, changing its normal direction
  - *Shift+Ctrl+Mousewheel* in the 3D renderer or the free slice plane widget itself to scroll up and down along the current slice axis

Back to [Tools](https://github.com/3dct/open_iA/wiki/Tools).