
# Higher Priority
 - Create a system for logging my changes to the architecture/hyperparameters, and the effects of those changes. The goal is to be able to say what changes had the biggest impact, so we can learn something from this process, rather than just random walking until we get something "good"

 - Improve the neural network architecture + hyperparameters to get better results

 - Create a better pipeline combining the Random Forest pre-filter and the neural network classifier, for both training and testing. The goal is to be able to do sensitivity tests like "If we change the redshift cutoff for what we consider a 'nearby dwarf', how does that change our results?"


# Lower Priority
 - Create a way for visualizing "how" a neural network makes the classification. One possibility is getting this to work: https://blog.keras.io/how-convolutional-neural-networks-see-the-world.html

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