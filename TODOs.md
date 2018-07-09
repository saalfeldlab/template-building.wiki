## For Fly-Light

* Ensure bridging scripts using ANTs preserve bit-depth (8 & 16 bit)
   * ANTs won't "internally" do the conversion - we'll just have to do it after the fact [see here](https://github.com/ANTsX/ANTs/blob/master/README.txt) 
   * > ANTS will output float images which you can convert to other types with the ANTS
ConvertImagePixelType tool.
   * Alternatively, convert every transform to a nrrd format that CMTK likes, and use CMTK to apply the transforms

* The template data:
   * [x] Convert to 16bit
   * [x] Compress

## TODOs
*  Try ANTs Dog without the last level to see how much faster it is, and how much the quality suffers.
   * Conclusion: it's not that much faster