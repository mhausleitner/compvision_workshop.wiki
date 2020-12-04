# Threshold: 


not a good idea, global value would override all darker points and only empowers the brightest one. For threshold aproach we could use an algorithm working on only neighbour regions

# Filter -first thoughts:

A bandwith filter could be used to reduce HF-noise(low pass) and then a high-pass to equalize grey levels and reduce oscillations

[Sample code](https://de.mathworks.com/matlabcentral/fileexchange/30947-gaussian-bandpass-filter-for-image-processing?product=IA)


# Filtering, histogram:
 Looks like a snowball exploded...

* histogram equilization
  TBD
* median filtering:
  Sharper picture but far from expected
* adaptive median filtering: 
  Algorithm taken from: [Gonzalez / Woods - Digital Image Processing 2nd Ed. P241]
  Image looks little bit "sharper"