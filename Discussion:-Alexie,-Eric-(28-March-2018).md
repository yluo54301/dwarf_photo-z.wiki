# Augmenting our training set

## Generative Adversarial Network (GAN)
* [Link to presentation from my Advanced Machine Learning seminar](https://docs.google.com/presentation/d/1xjLsMAiMoyPivnso6r9iNnvczVzGpb6Xe3NvX4osrRk/edit?usp=sharing)
* [Link to github repo](https://github.com/egentry/galaxyCGAN)

For the past month or so I've been trying to build a conditional GAN to generate infinitely many training examples for arbitrary combinations of stellar mass and redshift.  The status of the project can be seen in the presentation link above. There are two key slides highlighting the results: "Results: GAN generated images are decent" and "Results: GAN doesn’t always capture conditional label".  Basically, the GAN's generator tends to generate nice looking images, but it doesn't always capture the dependence of how the input label should affect the output image.

This might be able to be improved. A few ideas:
* Tweak the loss function, specifically for the _predictor_. Right now I've standardized redshift and log mass (i.e. scale them so that their standard deviations are both 1), and I'm doing an l2 (mean squared error) loss to combine them. In theory it'd be easy to add a hyperparameter that either rescales them (so their standard deviations aren't equal) or weights the contributions in the l2 norm (equivalent to the first option, just done later).
* Keep playing around with the balance between the predictor loss and the discriminator loss.
* Train on a larger, less biased set of galaxies. ([Example](https://github.com/egentry/galaxyCGAN/blob/master/simple%20gan%20-%20all%20galaxies.ipynb))

These tasks are pretty straightforward, and might be a good fit for an undergrad [or two] that Alexie knows.

## "Redshifting" local surveys
Rather than trying to get "new" images just through machine learning (without adding any new information) it might be better to find _actual_ new images of dwarf galaxies. There probably won't be enough to find more with the proper redshift distribution, but maybe we can use some more-local dwarfs and "redshift" them to the proper distribution.

I've created a page in the wiki ([Completeness Limits of Other Surveys](https://github.com/yluo54301/dwarf_photo-z/wiki/Completeness-Limits-of-Other-Surveys)) that discusses what surveys we might want and their drawbacks. In general, we will have to work around the trade-off of a survey being more deep or wider. Part of our challenge will be finding the survey that's best at being deep _and_ wide.

Then eventually we will need a way to "redshift" these galaxy images.  The easiest part will simply be scaling the galaxy using the angular diameter distance. Next most difficult will be worrying about getting the signal to noise right.  The [probably?] most difficult [by far?] part will be to take the original image bands and interpolate properly to the redshifted bands.

Ultimately, this redshifting approach will probably be primarily spun off to an undergrad. (But it might be a pretty big task for them.)

# To do
* Look into the details of the GAMA, PRIMUS and VIPERS surveys.
  * Find completeness limits for each. Make sure to check if there's special selection considerations
  * Read the GAMA papers in particular. 
    * How do they define their completeness (relative to what imaging data)? 
    * Read the paper[s] on the mass function and completeness.  
    * Look into the wide vs. deep subsets. 
    * Check the email from Simon Driver. 
    * Talk to Song.