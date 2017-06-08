# Numbers
we get approximately 0.5 million objects / sq. deg
 - PDR1 - WIDE: 52M objects (PDR 1)
 - PDR1 - COSMOS fake-wide (median seeing): 1.2M objects

Dwarfs in COSMOS field (Stellar mass between 10^8 - 10^9):
 - z < 0.1  :  200 objects 
 - z < 0.15 :  800
 - z < 0.2  : 1600 objects
 - z < 0.3  : 4700 objects

we estimate about 1000 true dwarfs / square degree (z<.2); 500/sq. deg. (z<0.15)
 - if we scale to 170 sq. deg we'd need at least 170,000
   - (Current public dataset for Wide is only 100 sq. deg. but the proprietary data is larger)

Is it better to do a straight magnitude cut, or to use the random forest classifier?
 - At 80% completeness (the highest that the random forest version goes),
  - a magnitude cut only reduces the number of objects by 4x
  - the random forest classifier reduces the number of objects by 100x for the sample completeness
  - [EDIT: add links to these figures: completeness as a function of number of objects/sq. deg., and completeness as a function of sample size reduction]


# Timing
Everything in this section assumes 5 image channels, initially 200x200 pixels, cutout to 50x50 pixels, unless otherwise noted.

## Reading in Data
### Benchmark (200 galaxies)
~8 seconds
(NB: this number may not be representative; I had already loaded the data multiple times, and that can make it run faster than the first load)

### Extrapolated (50,000 galaxies)


## Training DNN
### Benchmark (140 galaxies)
6 seconds


## Apply DNN
### Benchmark (200 galaxies)

### Extrapolated (50,000 galaxies)
