# Drosophila VNC template
## Processing
### Lens and stitching
* Lens corrected
* Stitched
### Template building
* Downsampled to and re-oriented ([canonicalDownsample](https://github.com/saalfeldlab/template-building/blob/master/scripts/canonicalDownsample))
* Converted to nii ([tif2nii](https://github.com/saalfeldlab/template-building/blob/master/scripts/tif2nii))
* Build template ([buildtemplateparallelRegularized.sh](https://github.com/saalfeldlab/template-building/blob/master/antsScripts/buildtemplateparallelRegularized.sh))
  * with parameters: ` -d 3 -m 15x25x45x10 -t "EL" -e "Gauss[1.0,1.5]" -s CC -g 0.25 -i 4 -n 1`