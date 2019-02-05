# Deformation field debugging

## Effect of quantization
* I quantized the `JRC2018F_JFRC2010` field, specifying the max error to be `0.08um` (quantization multiplier = 0.046188)
* [Compared](https://github.com/saalfeldlab/template-building/blob/master/src/main/java/process/DfieldComparisons.java) the results:
```
dfield1: [0, 0, 0, 0] -> [1426, 663, 412, 2], dimensions (1427, 664, 413, 3)
dfield2: [0, 0, 0, 0] -> [1426, 663, 412, 2], dimensions (1427, 664, 413, 3)
min error magnitude : 0.0
avg error magnitude : 0.011574032532083861
max error magnitude : 0.03883343141295593
```
Max error is within specified tolerance.  *Conclusion - quantization works*