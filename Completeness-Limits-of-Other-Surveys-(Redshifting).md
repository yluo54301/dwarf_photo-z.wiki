# Overview

The HSC images within the COSMOS field don't provide as large of a training set as we would like. Simply put, there aren't enough true positives of the types of dwarfs that we want. (There's only a few thousand, which is a little limited for training a DNN.)  

So, we would like to augment our training set with dwarfs from other surveys. We probably won't find enough true dwarfs at higher redshifts (z=0.15), but maybe we can find lots of local dwarfs, and "redshift" them to a more useful distance distribution. The details of how we'll "redshift" these images will go in a different wiki page, once it's worked out. For 

This page will just focus on which surveys might be useful for getting these local dwarf images. We'll leave the details of _how_ to redshift these images for another wiki page (once we figure those details out...).

# Magnitude Completeness of HSC

Before we start, let's get a sense of what we're starting with. 

![95% i-magnitude limit of dwarf galaxies (log M=8-9) as a function of redshift](https://github.com/yluo54301/dwarf_photo-z/raw/master/misc/linkable_images/2018_03/mag_completeness/HSC%20completeness%20plot.png)

The plot above is the main one for understanding what's going on. We're only looking at HSC galaxies in the COSMOS field, and we've filtered to include only the galaxies with log M = 8-9 (matching to the COSMOS catalog to get stellar mass). The distribution of mass and redshift (both from COSMOS) is then binned + plotted in the background.  Then (using different, rectangular bins) we bin by photo-z, and ask what is the i-band magnitude (as measured by HSC) that includes 95% of the galaxies within that bin. We define this as the 95% completeness curve.

![testing the dependence of the 95% i-magnitude limit curve on the mass range of the selected dwarfs](https://github.com/yluo54301/dwarf_photo-z/raw/master/misc/linkable_images/2018_03/mag_completeness/HSC%20completeness%20plot%20-%20by%20mass.png)

This second plot is similar to the first, but exploring how the completeness limit changes when we change the mass range used as an input. Specifically, we remake the completeness curve twice: once using log M = 8-8.5 galaxies, and then again using log M = 8.5-9 galaxies. If we had an infinitely good detector, then both curves should always be increasing, and the higher mass curve should be below the lower mass curve.  But, the survey is limited by reality. So we _loosely_ see an increase, but maybe not as much as I'd expect (especially given the reported i-band limits of ~26 for [HSC](http://hsc.mtk.nao.ac.jp/ssp/survey/) and [the relevant COSMOS survey](http://adsabs.harvard.edu/abs/2016arXiv160402350L).

![testing the dependence of the 95% i-magnitude limit curve on whether the galaxy was classified as actively star forming or passive](https://github.com/yluo54301/dwarf_photo-z/raw/master/misc/linkable_images/2018_03/mag_completeness/HSC%20completeness%20plot%20-%20by%20active.png)

And since we're at it, we might as well check the dependence of actively star forming vs. passive galaxies. We have so few passive galaxies, that it's probably not worth worrying about this plot soon. 

# Surveys
Hopefully more information to come...

## [GAMA](http://www.gama-survey.org/)
* Regular survey vs. Fainter survey:
  * In [original proposal](http://www.gama-survey.org/doc/2007-03-14_aat.pdf): See section `Depth`. Main sample is r = 19.8 mag (complete; ~1050 targets / deg^2), with secondary sample of r=20.5 mg *and* K_AB < 18.9 mag (75% downsampled [randomly?], 300 targets / deg^2). They expect for redshifts z<0.1, the second sample will be still highly complete in r, despite the K cut.
* [Expansion proposal](http://www.gama-survey.org/doc/2010-09-17_aat.pdf) (GAMA II - 2010): same limit of 19.8, just larger area
* Area: ~ 286 sq. deg.
* 215,000 objects (~120,000 with masses, i.e. z<.65)
* Relevant Datatables:
  * `StellarMasses > StellarMasses.logmstar`
  * `SpecCat > SpecObj.Z`
* ~3000 objects with 0 < z < 0.1 and 8 < log M_star < 9
* But will the **surface brightness completeness** become a problem around log M ~ 8?  They might understand the total magnitude completeness, but SDSS doesn't have a great surface brightness limit. Look into + think about this.

## [PRIMUS](https://primus.ucsd.edu/)
secondary link: (https://cass.ucsd.edu/~acoil/primus/Home.html)
* Forget the details. Some is color selected, some of it is not? We don’t want the color-selected sample
* [target selection](https://arxiv.org/abs/1011.4307): targetted all to i=22.5; can back out completeness to i=23. Some additional galaxies targeted based on IR magnitudes
* Prism-based spectra
* 9 sq. deg.  
* 130,000 "robust" objects; see [arxiv:1303.2672](https://arxiv.org/abs/1303.2672)
* out to z=1
* **Doesn't seem to include any stellar mass estimates**. In PRIMUS papers, it sounds like they construct but don't publish their own stellar mass estimates with the help of photometry from other surveys (e.g. COSMOS, XMM-LSS). See: [arXiv:1107.4368](https://arxiv.org/abs/1107.4368)
 * Maybe this wouldn't be too hard, **if** it had overlap with HSC imaging.

## [VIPERS](http://vipers.inaf.it/)
* **Focused on z~1 objects** (color-color selected for 0.5 < z < 1.2). This almost certainly means we don't want it.
* 24 sq. deg.
* 90,000 objects

## [Resolve](https://resolve.astro.unc.edu)
