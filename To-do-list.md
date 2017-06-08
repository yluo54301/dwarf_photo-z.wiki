 - Extend Random Forest implementation to get higher completeness cuts (lower probabilities of being a dwarf. Right now it's discretizing those probabilities, and we can't get to lower probabilities)
    - Getting to at least 90% would be a good start.

 - Create a clean version of the magnitude limit (95%) vs. redshift plot ([see the last plot of this notebook](https://github.com/egentry/dwarf_photo-z/blob/851374633af0247933f3d80798904631d54d47c7/dwarfz/data/explore_magnitude_limit.ipynb)). Add some extra lines for other surveys 
   - PRIMUS
   - GAMA
   - VVDS [mag limited version (limit was 22.5?)]
   - Deep2
   - We can get their quoted limits, but we can also make a plot for these surveys using the HSC cross-reference specz table. That'll show what the magnitude limit is in practice

  - Make a figure for predicted lensing signal to noise, as a function of redshift.

 - Shredding - when we get true Wide depth data, let's look at how many galaxies (and what redshifts) are being shredded. This might affect our completeness, depending on what redshift it goes out to. As a first step, we can look at how many HSC objects are paired to each COSMOS galaxy -- if a galaxy was shredded, there should probably be many HSC objects matched to a single COSMOS object.

 - Figure out how to link to plots inside of notebooks. Or make a folder in the repo for misc. plots to link here.