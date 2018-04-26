# JRC2018 Fly brain template

## Central brain
We have generated a unisex, female, and male central brain template.

### Image file locations 

All images are located in this directory:  
`/groups/saalfeld/public/jrc2018`

|  Resolution | Unisex | Female | Male |
| ----------- | ------ | ------ | ---- |
| 0.1882680 um isotropic | JRC2018_UNISEX_HRiso.nrrd | JRC2018_FEMALE_HRiso.nrrd | JRC2018_MALE_HRiso.nrrd |
| 0.38 um isotropic | JRC2018_UNISEX_38um_iso.nrrd | JRC2018_FEMALE_38um_iso.nrrd | JRC2018_MALE_38um_iso.nrrd |
| 0.44 um isotropic | JRC2018_UNISEX_40x.nrrd | JRC2018_FEMALE_40x.nrrd | JRC2018_MALE_40x.nrrd |
| 0.6214809 um isotropic | JRC2018_UNISEX_20x_gen1_iso.nrrd | JRC2018_FEMALE_20x_gen1_iso.nrrd | JRC2018_MALE_20x_gen1_iso.nrrd |
| 0.6214809 x 0.6214809 x 1.0 | JRC2018_UNISEX_20x_gen1.nrrd | JRC2018_FEMALE_20x_gen1.nrrd | JRC2018_MALE_20x_gen1.nrrd |
| 0.5189161 um isotropic | JRC2018_UNISEX_20xHR_iso.nrrd | JRC2018_FEMALE_20xHR_iso.nrrd | JRC2018_MALE_20xHR_iso.nrrd |
| 0.5189161 x 0.5189161 x 1.0 um | JRC2018_UNISEX_20xHR.nrrd | JRC2018_FEMALE_20xHR.nrrd | JRC2018_MALE_20xHR.nrrd |

### Bridge transformation locations 
| Bridge | location |
| ------ | -------- |
| Female to Unisex | /groups/saalfeld/public/jrc2018/transformations/U-F_bridge |
| Male to Unisex | /groups/saalfeld/public/jrc2018/transformations/U-M_bridge |

#### Examples
*  Female to unisex
```
/groups/saalfeld/public/jrc2018/code/femaleToUnisex <moving-image-in-jrc2018_MALE-space> <target-image-in-jrc_UNISEX-space> <output-file>
```
*  Male to unisex
```
/groups/saalfeld/public/jrc2018/code/maleToUnisex <moving-image-in-jrc2018_FEMALE-space> <target-image-in-jrc_UNISEX-space> <output-file>
```

### Summary

* TODO
	write script to:
	1) Apply transform CMTK or ants to a brain at some resolution and to some resolution
	2) Apply the concatenation of a M/F brain registration and bridge registration to an input brain image (at some resolution and to some resolution)

We compared the various templates and registration algorithms with respect to  quality and run time.
<Add two figures>
The winners are (sorted by increasing run time):
	'Algorithm-template'
	CMTK Hideo - JRC2018
	CMTK COG - JRC2018
	ANTs Dog - JRC2018

The winners are (sorted by decreasing quality / increasing speed ):
		ANTs Dog - JRC2018
		CMTK COG - JRC2018
		CMTK Hideo - JRC2018

This means that the fastest algorithm has the lowest quality and the fastest has the highest quality.  We suggest trying the fastest algorithm (CMTK Hideo) first for any given brain.  If the quality is not convincing, try the second fastest (CMTK COG).  If the quality is not convincing, try the third (ANTs Dog).  The scripts to perform the registration are here:
1. [cmtkHideo](https://github.com/saalfeldlab/template-building/blob/master/scripts/regScripts/cmtkHideo)
2. [cmtkCOG](https://github.com/saalfeldlab/template-building/blob/master/scripts/regScripts/cmtkCOG)
3. [ANTs Dog](https://github.com/saalfeldlab/template-building/blob/master/scripts/regScripts/antsRegDog8)

We suggest to register each brain to the M/F template rather than directly to the unisex template.


## VNC
We have generated unisex, female and male ventral nerve cord templates.

### Image file locations
|  Resolution | Unisex | Female | Male |
| ----------- | ------ | ------ | ---- |
| 0.1882680 um isotropic | JRC2018_VNC_UNISEX_HRiso.nrrd | JRC2018_VNC_FEMALE_HRiso.nrrd | JRC2018_VNC_MALE_HRiso.nrrd |
| 0.461122 x 0.461122 x 0.700000 um | JRC2018_VNC_UNISEX_447.nrrd | JRC2018_VNC_FEMALE_447.nrrd | JRC2018_VNC_MALE_447.nrrd |

### Bridge transformation locations 
| Bridge | location |
| ------ | -------- |
| Female to Unisex | /groups/saalfeld/public/jrc2018VNC/transformations/U-F_bridge |
| Male to Unisex | /groups/saalfeld/public/jrc2018VNC/transformations/U-M_bridge |

#### Examples
*  Female to unisex
```
/groups/saalfeld/public/jrc2018/code/femaleToUnisexVNC <moving-image-in-jrc2018_MALE-space> <target-image-in-jrc_UNISEX-space> <output-file>
```
*  Male to unisex
```
/groups/saalfeld/public/jrc2018/code/maleToUnisexVNC <moving-image-in-jrc2018_FEMALE-space> <target-image-in-jrc_UNISEX-space> <output-file>
```

### Summary

* TODO
	write script to:
	1) Apply transform CMTK or ants to a brain at some resolution and to some resolution
	2) Apply the concatenation of a M/F brain registration and bridge registration to an input brain image (at some resolution and to some resolution)

We have not done evaluation, but assume the same parameters to hold for the VNC as for the central brain.  

## OTHER TODOS
* TODO
	Try ANTs Dog without the last level to see how much faster it is, and how much the quality suffers.

## General code and scripts

* Run registration at one resolution, produce output at a different resolution:
  * `/groups/saalfeld/public/jrc2018/example/registerRender`
* Script that downsamples highest resolution images
  * /groups/saalfeld/public/jrc2018/code/downsampling
* How to downsample an image
  * `downsampleGauss -i <input image> -o <output image> -r "rx,ry,rz" -j <number of threads (optional)>`
    * where `rx`, `ry`, and `rz` are the desired x, y, and z-resolutions
    * See `registerRender` script above for examples 