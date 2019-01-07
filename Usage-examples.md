## Prerequisites
1) [Install this repository's code into your Fiji](https://github.com/saalfeldlab/template-building/blob/master/README.md#installation)
2) Install [the image transformer script](https://github.com/saalfeldlab/template-building/blob/master/fiji/transform_image.groovy) into your Fiji
3) Download the following for these examples:
* The [JFRC2010 template](https://github.com/VirtualFlyBrain/DrosAdultBRAINdomains/blob/master/template/JFRCtemplate2010.nrrd)
* The [JRC2018 Female template](https://figshare.com/s/afa673b1dcd163ad8f3f)
* The [bridging transformation](https://figshare.com/s/e1edeb2f893d6111e7d4) between them

4) Unzip the bridging transformation files, and convert the affine part to a text file with ANTs:
```
ConvertTransformFile 3 JRC2018F_JFRC2010_GenericAffine.mat JRC2018F_JFRC2010_Affine.mat --hm
```


