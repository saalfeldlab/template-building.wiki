## Motivation
Some applications apply transformations (deformation fields) on a small subset of the domain over which it is defined (e.g., transforming sparse points or skeletons). In these cases, it is unnecessary and wasteful to read the whole of the deformation field from file.  This format stores deformation fields as [HDF5](https://support.hdfgroup.org/HDF5/) files or [N5](https://github.com/saalfeldlab/n5) datasets, both of which enable blockwise, incremental loading from disk.

## Format specification
Store an affine transform and a deformation field as dataset in the HDF5 or N5 specification.

### Datasets
* The forward transforms are stored in the `dfield` dataset. 
* The inverse transform must be stored in the `invdfield` dataset (optional).

### Deformation fields
* Dimensionality
  * Currently only 3D deformation fields are supported.  
  * They are stored as a 4D dataset, whose dimensions are ordered `[Z,Y,X,3]` where the last dimension varies fastest contains displacement vector components.

* Block / cell size
  * Blocks must be of size `3` in their last dimension (i.e., block may not split across the displacement vector dimension). Otherwise, any block size is permissible.

* [Data type](https://support.hdfgroup.org/HDF5/doc1.6/UG/11_Datatypes.html)
  * Data can be stored as floating point (`H5T_NATIVE_FLOAT`,`H5T_NATIVE_DOUBLE`) types
  * or as signed integer types (`H5T_NATIVE_CHAR`, `H5T_NATIVE_SHORT`, `H5T_NATIVE_INT`)
  * If the type is an integer type, the dataset must stores a `quantization_multiplier` attribute (see below).

### Affine

### Attributes


## Code and usage examples