Note: PorosityAnalyzer has been extended to analyze arbitrary Features, and accordingly been renamed to [[FeatureAnalyzer]].

PorosityAnalyzer is a tool for a detailed evaluation and visual analysis of pore segmentation pipelines to determine the porosity in fiber-reinforced polymers. The tool consists of two modules: the computation module and the analysis module (see image above). The computation module enables a convenient setup and execution of distributed off-line-computations on industrial 3D X-ray computed tomography datasets. It allows the user to assemble individual segmentation pipelines in the form of single pipeline steps, and to specify the parameter ranges as well as the sampling of the parameter-space of each pipeline segment. The result of a single segmentation run consists of the input parameters, the calculated 3D binary-segmentation mask, the resulting porosity value, and other derived results (e.g., segmentation pipeline runtime). The analysis module presents the data at different levels of detail by drill-down filtering in order to determine accurate and robust segmentation pipelines. Overview visualizations allow to initially compare and evaluate the segmentation pipelines. With a scatter plot matrix (SPLOM), the segmentation pipelines are examined in more detail based on their input and output parameters. Individual segmentation-pipeline runs are selected in the SPLOM and visually examined and compared in 2D slice views and 3D renderings by using aggregated segmentation masks and statistical contour renderings.

**Video:**
https://youtu.be/a0aAQ71fcU0

**Publication:**
Johannes Weissenböck, Artem Amirkhanov, Eduard Gröller, Johannes Kastner, Christoph Heinzl, "PorosityAnalyzer: Visual Analysis and Evaluation of Segmentation Pipelines to Determine the Porosity in Fiber-Reinforced Polymers", IEEE Conference on Visual Analytics Science and Technology, 2016 (VAST 2016), pp. 101-110, October 2016, doi: [10.1109/VAST.2016.7883516](http://doi.org/10.1109/VAST.2016.7883516).

Further information:
https://www.cg.tuwien.ac.at/research/publications/2016/Groeller_2016_P6/

See also the info on the [[FeatureAnalyzer]] module and the [PorosityAnalyser module code](https://github.com/3dct/open_iA/tree/master/modules/PorosityAnalyser).

Back to [Tools](Tools).