[[http://www.3dct.at/cms2/images/software/Anw-Software_iAnalyse2_B600px.jpg]]

FeatureScout, formerly known as FiberScout, is designed to accurately analyze fiber-reinforced polymers with respect to their fiber/pore properties (for example, distribution of fiber lengths and fiber orientation). The individual fibers/pores can be selected and displayed by certain criteria. Fibers/pores with similar properties can be grouped into classes and stored with additional statistical information in a list. Specific visualization methods simultaneously show the spatial position of all defined fiber/pore classes in the CT volume data set.

All it requires is a comma-separated file (csv) describing these properties for each feature. A tool for creating this csv file (mainly targeted for pores) is included in the FeatureCharacteristics module, and available under "Filters -> Feature Characteristics -> Calculate Feature Characteristics". The input for this filter is an already segmented image where each feature (e.g. pore) has its own ID (as can be achieved by applying a Connected Component Filter).

**Video:**
https://youtu.be/iZPY2B_t7F8

**Publication:**
Johannes Weissenböck, Artem Amirkhanov, Weimin Li, Andreas Reh, Alexander Amirkhanov, Eduard Gröller, Johann Kastner, Christoph Heinzl: "FiberScout: An Interactive Tool for Exploring and Analyzing Fiber Reinforced Polymers", 2014 IEEE Pacific Visualization Symposium, Yokohama, 2014, pp. 153-160, doi: [10.1109/PacificVis.2014.52](https://doi.org/10.1109/PacificVis.2014.52).

**User Guide:**

- [[Object Characteristics]]: A short guide into the preprocessing to generate data accepted by FeatureScout, for a given volume containing some objects of interest.

- A short introduction into how to use FeatureScout for the analysis of pores is available [in the MObjects documentation](https://github.com/3dct/open_iA/wiki/MObjects#quick-start-user-guide); in case you're not interested in MObjects, ignore steps 10-12 there.

See also the [FeatureScout module code](https://github.com/3dct/open_iA/tree/main/modules/FeatureScout).

Back to [Tools](Tools).
