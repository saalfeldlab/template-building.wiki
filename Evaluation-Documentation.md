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

### Skeleton distances
Once distance transforms are computed for every transformed skeleton, we measure the distances between skeletons as follows:
1) Compute the distance transforms of two skeletons.
2) For a point **x** on skeleton A, the distance to skeleton B _is_ the value of the distance transform of skeleton B at **x**.
3) Collect the data for all points, recording the compartment label to which each point belongs.

See the discussion in [the paper](https://www.biorxiv.org/content/early/2018/07/25/376384) for the benefits and drawbacks of this approach.

* The script [distDataPairComp](https://github.com/saalfeldlab/template-building/blob/master/scripts/distDataPairComp) performs steps (2) and (3) above.
  * Usage: `distDataPairComp <skeleton image A> <skeleton image B> <skeleton distance transform A> <skeleton distance transform B> <compartment label image> <filename suffix>`