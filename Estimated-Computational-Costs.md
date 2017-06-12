# Numbers
HSC-Wide finds approximately 0.5 million objects / sq. deg

| Dataset       | # Objects           | Data Release | 
| ------------- |-------------:|:-------------:|
| Wide      | 52M | PDR 1 |
| COSMOS fake-Wide (median seeing)      | 1.2M | PDR 1 |


Dwarfs in COSMOS field (Stellar mass between 10^8 - 10^9):

|        | # Dwarfs           |
| ------------- |-------------:|
| z < 0.1      | 200 |
| z < 0.15     | 800      |
| z < 0.2 | 1600      |
| z < 0.3 | 4700      |


we estimate about 1000 true dwarfs / square degree (z<.2); 500/sq. deg. (z<0.15)
 - if we scale to 170 sq. deg we'd need at least 170,000
   - (Current public dataset for Wide is only 100 sq. deg. but the proprietary data is larger)

Is it better to do a straight magnitude cut, or to use the random forest classifier?
 - At 80% completeness (the highest that the random forest version goes),
  - a magnitude cut only reduces the number of objects by 4x
  - the random forest classifier reduces the number of objects by 100x for the sample completeness
  - check out the red-blue-green plots in [this notebook](https://github.com/egentry/dwarf_photo-z/blob/851374633af0247933f3d80798904631d54d47c7/dwarfz/catalog_only_classifier/classifier_ROC_curves.ipynb) [EDIT: add the images directly, once I figure out how to link to images in notebooks. Specifically we're interested in the completeness vs. number of objects / sq. deg. plot]



# Timing
Everything in this section assumes 5 image channels, initially 200x200 pixels, cutout to 50x50 pixels, unless otherwise noted.  These times were run on my Macbook Pro (Late 2013); when I run on my Mac Pro (Mid 2010), it takes ~7x longer to read in data, and ~5x longer to train; application run-time is about the same.

## Reading in Data
### Benchmark (200 galaxies)
~8 seconds
(NB: this number may not be representative; I had already loaded the data multiple times, and that can make it run faster than the first load)

### Extrapolated (50,000 galaxies)
50 minutes

## Training DNN
### Benchmark (140 galaxies)
6 seconds

### Extrapolated (1200 galaxies)
50 seconds

## Apply DNN
### Benchmark (200 galaxies)
0.7 seconds

### Extrapolated (50,000 galaxies)
3 minutes


# Storage requirements 
50000 galaxies * 5 channels * 50px * 50px * 8 bytes = 5 GB

(50px * 50px should be 10" * 10", if I remember the pixel scale correctly)
(EDIT: add a sample image of the size 50*50 pix)