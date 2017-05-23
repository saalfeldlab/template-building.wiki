### How I cropped the female template
```
IJ.run(imp, "Slice Remover", "first=1 last=78 increment=1");
IJ.run(imp, "Slice Remover", "first=966 last=1024 increment=1");
imp.setRoi(275,120,3250,1550);
IJ.run(imp, "Crop", "");
```