## Registration accuracy measure
This section describes the code implementing the measure of registration accuracy used in [our paper](https://www.biorxiv.org/content/early/2018/07/25/376384).

### Image rendering
When ANTs (`WarpImageMultiTransform`) and CMTK (`reformatx`) routines are not appropriate, we use custom code to render transformed images:
* [This script](https://github.com/saalfeldlab/template-building/blob/master/scripts/renderTransformed) calls [this code](https://github.com/saalfeldlab/template-building/blob/master/src/main/java/process/RenderTransformed.java)
* Usage `renderTransformed <image-to-transform> <output> <output-interval> [-i] <transformlist...> [-q nThreads]`                                                                                                                           
  * Details on specifying a transformation list can be found [here](https://github.com/saalfeldlab/template-building/wiki/Transformations).

### Distance transforms
* Distance transforms are computed by [this script](https://github.com/saalfeldlab/template-building/blob/master/scripts/runDistanceTransform) which calls [this code](https://github.com/saalfeldlab/template-building/blob/master/src/main/java/evaluation/RunDistanceTransform.java).
* Usage: `runDistanceTransform <input binary image path> <output distance image path>`