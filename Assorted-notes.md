### How I cropped the female template
```
IJ.run(imp, "Slice Remover", "first=1 last=78 increment=1");
IJ.run(imp, "Slice Remover", "first=966 last=1024 increment=1");
imp.setRoi(275,120,3250,1550);
IJ.run(imp, "Crop", "");
```

### Testing cmtk to displacement field
A displacement field:
```
/nrs/saalfeld/john/projects/flyChemStainAtlas/cmtk_test/MakeAverageBrain/Registration/warp/start-1_F-A5_01_warp_m0g80c8e1e-1x26r4.list/defField.tif
```
```bash
$echo "356 287 119" | streamxform -- registration
344.464788 289.786881 113.647421
```
This is consistent with the values at `(356,287,119)` in:
```
out-[xyz].nrrd
```
