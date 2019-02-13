Our [hdf5 format](https://github.com/saalfeldlab/template-building/wiki/Hdf5-Deformation-fields) for transformations enables quantization of displacement values to reduce file size.  It is also possible to store multiple displacement fields at different resolutions (downsample factors). Here we measure the errors incurred when quantizing and downsampling deformation fields, using our "bridging transformations." 

### Results
<table border="1" class="dataframe">
  <thead>
    <tr>
      <th>Target template</th>
      <th>Source template</th>
      <th>Downsample factor</th>
      <th>Direction</th>
      <th>mean</th>
      <th>median</th>
      <th>max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="18" valign="top">JRC2018F</th>
      <th rowspan="6" valign="top">FCWB</th>
      <th rowspan="2" valign="top">1</th>
      <th>ixfm</th>
      <td>0.006438</td>
      <td>0.002761</td>
      <td>0.036021</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.010671</td>
      <td>0.010094</td>
      <td>0.032244</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">2</th>
      <th>ixfm</th>
      <td>0.010077</td>
      <td>0.003238</td>
      <td>0.282264</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.015452</td>
      <td>0.012649</td>
      <td>0.318102</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">4</th>
      <th>ixfm</th>
      <td>0.028926</td>
      <td>0.004059</td>
      <td>1.109862</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.041967</td>
      <td>0.019250</td>
      <td>0.914898</td>
    </tr>
    <tr>
      <th rowspan="6" valign="top">JFRC2010</th>
      <th rowspan="2" valign="top">1</th>
      <th>ixfm</th>
      <td>0.011600</td>
      <td>0.011190</td>
      <td>0.035953</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.013564</td>
      <td>0.013024</td>
      <td>0.041042</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">2</th>
      <th>ixfm</th>
      <td>0.019622</td>
      <td>0.016937</td>
      <td>0.243509</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.022493</td>
      <td>0.018962</td>
      <td>0.269330</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">4</th>
      <th>ixfm</th>
      <td>0.062983</td>
      <td>0.049199</td>
      <td>0.840153</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.071045</td>
      <td>0.052998</td>
      <td>1.088046</td>
    </tr>
    <tr>
      <th rowspan="6" valign="top">JFRC2013</th>
      <th rowspan="2" valign="top">1</th>
      <th>ixfm</th>
      <td>0.010517</td>
      <td>0.010522</td>
      <td>0.037791</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.011967</td>
      <td>0.011494</td>
      <td>0.037541</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">2</th>
      <th>ixfm</th>
      <td>0.015921</td>
      <td>0.013978</td>
      <td>0.313879</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.016959</td>
      <td>0.014803</td>
      <td>0.201816</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">4</th>
      <th>ixfm</th>
      <td>0.045357</td>
      <td>0.028898</td>
      <td>0.860191</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.046943</td>
      <td>0.032022</td>
      <td>0.751963</td>
    </tr>
    <tr>
      <th rowspan="18" valign="top">JRC2018U</th>
      <th rowspan="6" valign="top">JFRC2010</th>
      <th rowspan="2" valign="top">1</th>
      <th>ixfm</th>
      <td>0.011587</td>
      <td>0.011152</td>
      <td>0.035081</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.013412</td>
      <td>0.012913</td>
      <td>0.042212</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">2</th>
      <th>ixfm</th>
      <td>0.019891</td>
      <td>0.017134</td>
      <td>0.314212</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.022410</td>
      <td>0.018926</td>
      <td>0.292309</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">4</th>
      <th>ixfm</th>
      <td>0.063698</td>
      <td>0.049757</td>
      <td>0.759477</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.070460</td>
      <td>0.052502</td>
      <td>0.949169</td>
    </tr>
    <tr>
      <th rowspan="6" valign="top">JFRC2013</th>
      <th rowspan="2" valign="top">1</th>
      <th>ixfm</th>
      <td>0.010220</td>
      <td>0.010311</td>
      <td>0.035432</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.011869</td>
      <td>0.011427</td>
      <td>0.037649</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">2</th>
      <th>ixfm</th>
      <td>0.015112</td>
      <td>0.013440</td>
      <td>0.282079</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.016434</td>
      <td>0.014465</td>
      <td>0.204005</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">4</th>
      <th>ixfm</th>
      <td>0.042249</td>
      <td>0.026443</td>
      <td>0.887520</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.044366</td>
      <td>0.029888</td>
      <td>0.685095</td>
    </tr>
    <tr>
      <th rowspan="6" valign="top">JRC2018F</th>
      <th rowspan="2" valign="top">1</th>
      <th>ixfm</th>
      <td>0.013220</td>
      <td>0.013031</td>
      <td>0.036252</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.013277</td>
      <td>0.013088</td>
      <td>0.037465</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">2</th>
      <th>ixfm</th>
      <td>0.013677</td>
      <td>0.013080</td>
      <td>0.128130</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.013598</td>
      <td>0.013028</td>
      <td>0.098704</td>
    </tr>
    <tr>
      <th rowspan="2" valign="top">4</th>
      <th>ixfm</th>
      <td>0.027382</td>
      <td>0.020838</td>
      <td>0.555527</td>
    </tr>
    <tr>
      <th>xfm</th>
      <td>0.027301</td>
      <td>0.020620</td>
      <td>0.400653</td>
    </tr>
  </tbody>
</table>