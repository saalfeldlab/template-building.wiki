## Motivation
Some applications apply transformations (deformation fields) on a small subset of the domain over which it is defined (e.g., transforming sparse points or skeletons). In these cases, it is unnecessary and wasteful to read the whole of the deformation field from file.  This format stores deformation fields as [HDF5](https://support.hdfgroup.org/HDF5/) files or [N5](https://github.com/saalfeldlab/n5) datasets, both of which enable blockwise, incremental loading from disk.

## Format specification
Store an affine transform and a deformation field as dataset in the HDF5 or N5 specification.

### Datasets
* The forward transforms are stored in the `dfield` dataset. 
* The inverse transform must be stored in the `invdfield` dataset (optional).

## Code and usage examples