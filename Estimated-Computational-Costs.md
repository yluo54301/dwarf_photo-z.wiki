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

# Timing
Everything in this section assumes 5 image channels, initially 200x200 pixels, cutout to 50x50 pixels, unless otherwise noted.  These times were run on my Macbook Pro (Late 2013); when I run on my Mac Pro (Mid 2010), it takes ~7x longer to read in data, and ~5x longer to train; application run-time is about the same.

## Reading in Data

| | Number of Objects | Runtime|
|-|--:|--:|
|Benchmark |200 | 8 sec|
|Extrapolated | 50,000 | 50 min|

(NB: this benchmark may not be representative; I had already loaded the data multiple times, and that can make it run faster than the first load. Also, I was reading in from a solid state drive)



## Training DNN

| | Number of Objects | Runtime|
|-|--:|--:|
|Benchmark |140 | 6 sec|
|Extrapolated | 1200 | 50 sec|

## Apply DNN

| | Number of Objects | Runtime|
|-|--:|--:|
|Benchmark |200 | 0.7 sec|
|Extrapolated | 50,000 | 3 min|



# Storage requirements 
50000 galaxies * 5 channels * 50px * 50px * 8 bytes = 5 GB

(50px * 50px should be 10" * 10", if I remember the pixel scale correctly)

For reference, here's a single-band (50 pix)^2 cutout. There's nothing special about this galaxy; it's just meant to give you a sense of the resolution and level of pixelation.

![sample galaxy cutout (single band; 50pix * 50 pix)](https://github.com/yluo54301/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_12-sample-cutout.png?raw=true)