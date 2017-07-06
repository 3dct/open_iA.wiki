open_iA supports several file formats. It reads:
* Raw images (uncompressed binary data) (any extension; automatically detected as such: \*.pro, \*.raw, \*.rec, \*.vol)
* [MetaImage](https://itk.org/Wiki/ITK/MetaIO/Documentation#ITK_MetaIO) (\*.mhd, \*.mha)
* VG Studio Scenes (\*.vgi)
* [DICOM series](http://gdcm.sourceforge.net/wiki/index.php/Main_Page) (\*.dcm)
* [Nearly raw raster data](http://teem.sourceforge.net/nrrd/index.html) (NRRD) (\*.nrrd)
* Olympus FluoView files (\*.oif)
* AmiraMesh files (\*.am) (only the uncompressed volume data format)
* Serial VTK Image data (\*.vti)
* Several common image formats (\*.bmp, \*.jpg/\*.jpeg, \*.png, \*.tiff/\*.tif) (plus stacks of such images as volumes)
* (to be introduced:) Hierarchical Data Format v5 (HDF5) (\*.hdf5, \*.he5, \*.h5)
* (to be introduced:) Matlab (\*.mat) files (.mat file format version 7.3, which uses HDF5, see https://mathworks.com/help/matlab/import_export/mat-file-versions.html)
* [STL files](https://en.wikipedia.org/wiki/STL_(file_format)) (Polygon data) (\*.stl)

It writes:
* MetaImage
* AmiraMesh files (only the uncompressed volume data format)
* (to be introduced:) ITK HDF5 files
* STL files