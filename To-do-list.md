
 - Re-create the training set using n-fold selection.
    - Right now, I take the COSMOS data, and I train a Random Forest classifier with 90% of the data. I then apply that model to the remaining 10% of the data to create a representative training set (as well as for some validation diagnostics).  This is a major limitation to the size of my training set -- we're effectively creating a DNN training set from only .2 sq. deg. of the COSMOS field, rather than the full 2 sq. deg. -- we only have ~200 objects to train the DNN, rather than the 2000 objects of the full COSMOS field.
   - We can't simply feed all of the COSMOS objects into a single RF classifier -- the classifier can't know about any of the galaxies we'll be applying it to. This is especially important because the RF is basically a look-up table -- it'll look up the galaxy that it's already seen before, and just spit out the correct answer, without really needing to try.
   - What I propose doing, is doing an approach similar to n-fold validation.  I propose partitioning the data into 10 equal chunks. We then train 10 RF classifiers, each of which only sees 9 chunks.  Then each of these classifiers is applied to the chunk that they didn't see -- this gives a robust probability for *every* object in the COSMOS field, allowing us to get the full 2000 objects for the DNN training.
   - We then save (if possible) all 10 of these models. When applying it to the full Wide dataset, we average the probabilities across all 10 models. (Random Forest already does a similar ensemble process internally)

 - Figure out how to save + load RandomForest models, hopefully in a portable way (not with pickle)

 - When the true Wide depth data is reduced for the COSMOS field, re-create the training set + catalog-only Random Forest classifier

 - Create a clean version of the magnitude limit (95%) vs. redshift plot ([see the last plot of this notebook](https://github.com/egentry/dwarf_photo-z/blob/851374633af0247933f3d80798904631d54d47c7/dwarfz/data/explore_magnitude_limit.ipynb)). Add some extra lines for other surveys 
   - PRIMUS
   - GAMA
   - VVDS [mag limited version (limit was 22.5?)]
   - Deep2
   - We can get their quoted limits, but we can also make a plot for these surveys using the HSC cross-reference specz table. That'll show what the magnitude limit is in practice

  - Make a figure for predicted lensing signal to noise, as a function of redshift.

 - Shredding - when we get true Wide depth data, let's look at how many galaxies (and what redshifts) are being shredded. This might affect our completeness, depending on what redshift it goes out to. As a first step, we can look at how many HSC objects are paired to each COSMOS galaxy -- if a galaxy was shredded, there should probably be many HSC objects matched to a single COSMOS object.