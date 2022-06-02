The XVRA module enables the collaborative analysis of objects (fibers, pores, etc.) on both a screen (normal desktop or large touch screen) as well as in VR/AR.

**Publications:**
- A. Gall, B. Fröhler, J. Maurer, J. Kastner, and C. Heinzl: Cross-Virtuality Analysis of Rich X-Ray Computed Tomography Data for Materials Science Applications, Nondestructive Testing and Evaluation, doi: [10.1080/10589759.2022.2075864](https://doi.org/10.1080/10589759.2022.2075864)
- Presented at the Industrial Computed Tomography conference 2022, see https://www.ndt.net/search/docs.php3?id=26566

### User Guide

Actions with Right Controller:

  1. Picking is detected at the bottom inner edge of the controller and activated by pressing the trigger inside cube in the MiM or the fiber model.
  2. Multi-selection is made possible by holding one grip and then picking by triggering the right controller. To confirm the selection release the grip. Deselection by selecting the already selected cube again.
  3. Pressing the trigger outside an object resets any highlighting.
  4. Pressing the Application Button switches between similarity network and fiber model (only possible if MiM is present).
  5. Picking two cubes (Multi-selection) in the similarity network opens the Histo-book through which the user can switch between the distributions by holding the right trigger - swiping left or right and releasing it.
  6. The Trackpad changes the octree level or feature (both only possible if MiM is present) and resets the Fiber Model. Octree Level can be adjusted by pressing up (higher/detailed level) and down (lower/coarser level) on the trackpad. Feature can be changed by pressing right (next feature) and left (previous feature) on the trackpad.

Actions with Left Controller:

  1. Pressing the Application Button shows or hides the MiM.
  2. Pressing the trigger changes the displacement mode.
  3. The Trackpad changes the applied displacement (only possible if MiM is present) or the Jaccard index (only possible if similarity network is shown). Displacement can be adjusted by pressing up (shift away from center) and down (merge together) on the trackpad. Jaccard index can be changed by pressing right (shows higher similarity) and left (shows lower similarity) on the trackpad.
  4. By holding one grip and then pressing the trigger on the right controller the AR View can be turned on/off.

Actions using Both Controllers:

 1. Pressing a grid button on both controllers zooms or translates the world. The zoom can be controlled by pulling controllers apart (zoom in) or together (zoom out). To translate the world both controllers pull in the same direction (grab and pull closer or away).

See also the [XVRA module code](https://github.com/3dct/open_iA/tree/develop/modules/XVRA); XVRA internally uses the [[FeatureScout]] and the [[ImNDT]] modules.

Back to [Tools](https://github.com/3dct/open_iA/wiki/Tools).