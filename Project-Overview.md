What are we doing exactly? How does data flow through the pipeline we're building?

# Goal
Identify low redshift dwarf galaxies. When we say "low redshift" and "dwarf galaxy" we mean
  - low redshift: z < 0.15

    AND
  - dwarf galaxy: 10^8 < M_stellar < 10^9

Right now we are treating this as a **binary classification problem**: given a particular object, we classify whether we think it is/isn't a low redshift dwarf.  If things go well, maybe we'll be able to squeeze more information out of the neural network, not just a binary classification.

Here's what the galaxy demographics look like in COSMOS (we're trying to find galaxies in the red box):

![COSMOS demographics (2d histogram of photo-z and stellar mass](https://github.com/egentry/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_15-COSMOS%20demographics.png?raw=true)

## Science Motivation
We'd like to do weak lensing around the lowest mass galaxies that we can. But as you go to lower masses, lensing signal drops. In order to do a stacked analysis, we'll need lots of dwarf galaxies. Fortunately the Hyper Suprime Cam (HSC) has lots of galaxies -- we just have to figure out which ones are low redshift + dwarfs.

## Deep Neural Network Motivation
Traditionally redshifts and stellar masses are done using reduced photometry, rather than image-level data. Why are you trying an approach that requires image-level data?

Photometric redshifts, especially for low redshift dwarfs, have lots of degeneracies in photometry-space -- it's easy for a low redshift dwarf to look like a z~2, more massive galaxy.  These degeneracies can sometimes be broken with narrow-band photometry, but we don't any datasets that are large enough and include narrowband photometry.  What we do have is a large dataset with very *deep* imaging (in broadbands) -- maybe this depth will add extra spatial information to help break the photometric degeneracies? For example, maybe low redshift dwarfs are more/less clumpy than more massive high redshift galaxies.

Here's a proof-of-concept -- both galaxies shown below were chosen using a photometry-only catalog, but only one is a true low redshift dwarf. While their photometries are very similar, their morphology is clearly different. This is an example of the pixel-level data that we are hoping to leverage.

![Example HSC galaxies with similar photometries. Left: a true low redshift dwarf. Right: a more massive high redshift galaxy which might be confused as a dwarf](https://github.com/egentry/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_12-sample-good-and-bad-galaxies.png?raw=true)


But it's also possible the image-level data won't help that much.  Still, we think it's worth a shot.

# Available data

[Hyper Suprime Cam (HSC) survey](http://hsc.mtk.nao.ac.jp/ssp/)

  - [Catalog data](https://hsc-release.mtk.nao.ac.jp/doc/index.php/tools/) for identified objects:
     - photometry (cmodel, kron, aperture, etc.)
     - size/shape estimates
     - [photometric redshifts](https://hsc-release.mtk.nao.ac.jp/doc/index.php/photometric-redshifts/) 
  - Image data for identified objects:
     - 5 broadbands: *g*, *r*, *i*, *z*, *y*
     - some narrow band imaging does exist, but not for the Wide layer.

## Training using COSMOS data
The input data (listed above) isn't enough to build a neural network. We need a labelled training dataset: a set of images, and a trustworthy set of classification results for those galaxies.  For a training set, we chose Wide layer objects within the [COSMOS field](http://cosmos.astro.caltech.edu/), using stellar masses and photo-z's from the [L'aigle et al. (2016) catalog](http://adsabs.harvard.edu/abs/2016ApJS..224...24L).

![COSMOS field, showing which objects were successfully matched to HSC objects](https://github.com/egentry/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_15-HSC_COSMOS_field_completeness.png?raw=true)

### Why trust L'aigle's photometric catalog?
Wait, you're using photometric redshifts, as the truth table for a photometric project? Isn't that doubly unreliable?

Sort of. First, we think their photometry-based results are probably high quality -- there's ~30 bands (including multiple narrow bands). This gives lots of hope for breaking the degeneracies that affect photometric redshifts and stellar masses. (Note: in the galaxies shown above, the COSMOS photo-z's were able to get the correct redshift [i.e. consistent with published spec-z's], while the HSC photo-z's were not correct.) 

Second, this allows us to have uniform coverage within the redshift; if we only trained on HSC objects which already had public spec-z's, then we'd have to worry about having a non-representative training set. (See: [Beck et al. 2017](http://adsabs.harvard.edu/abs/2017MNRAS.468.4323B)).  So we pay a [hopefully small] cost, in exchange for not having to worry about [ignorability](https://en.wikipedia.org/wiki/Ignorability).

# Follow the Data

### 1) HSC Pipeline
 Images get fed through HSC's pipeline, resulting in the cataloged data. (Objects identified, fluxes measured, etc)
   - I don't do this myself. [This has already been done](https://arxiv.org/abs/1702.08449).
   - When you filter out objects with bad photometry, the remaining objects are ~0.2% pure (only ~1 in 500 objects is actually a low redshift dwarf)

### 2) Pre-cut (photometry only)
 I use my [pre-cuts](https://github.com/egentry/dwarf_photo-z/wiki/The-Pre-cuts) to reduce the sample size from 500,000 objects / sq. deg. to 500-1000 objects / sq. deg.  This is done using a Random Forest classifier, with cmodel photometry and [FRANKEN-Z](https://github.com/joshspeagle/frankenz) photometric redshifts. 
   - This gets us to a completeness of 80% and a purity of ~30%.
   - The code for this currently lives in `dwarfz/catalog_only_classifier/classifier_ROC_curves.ipynb` [(link)](https://github.com/egentry/dwarf_photo-z/blob/master/dwarfz/catalog_only_classifier/classifier_ROC_curves.ipynb)

![completeness of our Random Forest classifier as a function of estimated number of objects per square degree that it accepts (paramterized by the probability threshold for it selecting vs. rejecting an object)](https://github.com/egentry/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_15-completeness_vs_density-simplified.png?raw=true)

![purity of our Random Forest classifier as a function of estimated number of objects per square degree that it accepts (paramterized by the probability threshold for it selecting vs. rejecting an object)](https://github.com/egentry/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_15-purity_vs_density-simplified.png?raw=true)


### 3) Constructing a DNN
 I construct a deep convolutional neural network using [keras](https://keras.io/).
   - The code for this currently lives in `dwarfz/DNN/keras_prototype.ipynb` [(link)](https://github.com/egentry/dwarf_photo-z/blob/master/dwarfz/DNN/keras_prototype.ipynb)

    ```model = Sequential()

    model.add(Conv2D(n_conv_filters, conv_kernel_size,
                     padding='same', input_shape=input_shape))
    model.add(Activation('relu'))
    model.add(MaxPooling2D(pool_size=(2, 2)))
    model.add(Dropout(dropout_fraction))


    model.add(Conv2D(n_conv_filters, conv_kernel_size*2,
                     padding='same', input_shape=input_shape))
    model.add(Activation('relu'))
    model.add(MaxPooling2D(pool_size=(2, 2)))
    model.add(Dropout(dropout_fraction))
    
    model.add(Flatten())
    model.add(Dense(2*nb_dense))
    model.add(Dense(nb_dense))
    model.add(Dense(1, activation="sigmoid"))```

### 4) Training the DNN
 The network is trained on ~1000 galaxy images from the COSMOS field, about 1/3 of which are true low-z dwarfs.

Below, we show a sample single-band sample image of the images we'll be using as inputs. It's about the size (~20") and resolution we expect to use, except we'll be using 5-band data, rather than this 1-band image. Images will have an [arcsinh magnitude stretch](http://classic.sdss.org/dr7/algorithms/fluxcal.html) applied to the surface brightness of each pixel, and will not be renormalized (i.e. the images will retain information about their apparent magnitudes). 

![](https://github.com/egentry/dwarf_photo-z/raw/master/misc/linkable_images/2017_06/2017_06_12-sample-cutout.png?raw=true)

### 5) Applying the DNN
 The network is applied to ~170,000 galaxies in the HSC Wide layer.

