# Deformation field debugging

## Effect of quantization
* I quantized the `JRC2018F_JFRC2010` field, specifying the max error to be `0.08um` (quantization multiplier = 0.046188)
* [Compared](https://github.com/saalfeldlab/template-building/blob/master/src/main/java/process/DfieldComparisons.java) the results:

<details>
<summary><b>Command</b></summary>

```
compareDfields /groups/saalfeld/public/jrc2018/transformations/jrc2018F-jfrc2010/JRC2018F_JFRC2010_Warp.nii /groups/saalfeld/public/jrc2018/transformations/quant/JRC2018F_JFRC2010_transform_quant16.h5 0.08
```

</details>

```
dfield1: [0, 0, 0, 0] -> [1426, 663, 412, 2], dimensions (1427, 664, 413, 3)
dfield2: [0, 0, 0, 0] -> [1426, 663, 412, 2], dimensions (1427, 664, 413, 3)
min error magnitude : 0.0
avg error magnitude : 0.011574032532083861
max error magnitude : 0.03883343141295593
```
Max error is within specified tolerance.  *Conclusion - quantization works*

## Effect of downsampling

### Subsampling (mine)
I subsampled with imglib2: `Views.subsample( field, 2, 2, 2, 1 )` where the 4th dimension stores displacement vector components.  

<details>
<summary><b>Command</b></summary>

```
downsampleDfield \
    -d /groups/saalfeld/public/jrc2018/transformations/jrc2018F-jfrc2010/JRC2018F_JFRC2010_Warp.nii \
    -o /nrs/saalfeld/john/tests/dfield_downsample_tests/jrc18F_jfrc2010/dfield_downMy.nii \
    -f 2,2,2,1 --sample
```

</details>

Max error is larger than I'd like.
```
 dfield1: [0, 0, 0, 0] -> [1426, 663, 412, 2], dimensions (1427, 664, 413, 3)
 dfield2: [0, 0, 0, 0] -> [713, 331, 206, 2], dimensions (714, 332, 207, 3)
min error magnitude : 0.0
avg error magnitude : 0.00560486476846499
max error magnitude : 0.2579358430108029
```

