# Motivation

The HSC Wide dataset is a pretty big dataset -- the Public Data Release 1 includes ~52 million objects, and is ~57 TB of data. As the data releases continue, this'll grow -- the internal data already includes >180 million objects, stored over ~250 TB.  While we'd love to apply a sophisticated neural network to each object, that's not feasible in terms of runtime or storage requirements. So, we have to apply some kind of a "pre-cut" to limit the sample size of what we'll run through the neural network.

# Goal

We want to create a probabilistic classifier that looks at catalog-level photometry, and outputs a probability of that object being a low redshift dwarf galaxy. At this stage, we are more worried about keeping *completeness* high, rather than *maximizing purity*. Basically we want to estimate what a reasonable number of targets would be (after the pre-cut), then optimizing the completeness while keeping the sample size reduction factor fixed.

Specifically, we want to identify 500-1000 objects per square degree (~170,000 objects over the full Wide dataset), and then build a photometry-only classifier is most complete within that constraint.

# Description of Tested Algorithms
## Magnitude Cut
This is a classic astronomy approach: we know that these low redshift galaxies should be brighter than the overall population, so we could simply take the brightest galaxies (500-1000/sq. deg.) in a field, and call that our pre-cut.  This has the benefit of being very easy to understand. This has the downside of only using 1 band of photometry, when we have 5 bands of data available to us.

To understand the motivation behind this approach, check out the clear differences in the magnitude distribution between dwarf and non-dwarf populations:![i-band magnitude distributions for dwarfs and non-dwarfs](https://github.com/yluo54301/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_12-magnitude_distribution.png?raw=true)


## Logistic Regression
This effectively looks for the best dividing line in parameter space; the only fancy complication is that it tries to estimate a probability of its classification based on how close/far a point is from that dividing line.

It has the benefit of being easy to interpret, and using all 5-bands of data. It has the downside of assuming a specific functional form for the divide, which might not be supported by the data.

Note: This is ultimately a generalization of the Magnitude Cut approach listed above. If only one of the magnitudes is useful, and the data supports a simple threshold, then this algorithm will recover the same magnitude cut as determined above.

## Random Forest
This is effectively an approach that chooses a smart way to bin up your training set. When you pass it a new object, it'll go that the correct bin in parameter space, and see whether the objects in that bin were typically dwarfs or non-dwarfs.

This has the benefit of being purely data-driven: we're not assuming there's a single dividing line in parameter space, nor are we assuming any functional form for the dividing line[s]. This also has the benefit of easily handling all 5 bands of photometry, along with any other catalog-level data we want to pass it.

This has the downside of being difficult to interpret. Since it's effectively a complicated method to bin up parameter space, it doesn't allow you to make easy statements like "we made <example> color-magnitude cut", which could be easily used by other groups.

(Note: my description of this approach is over-simplisitic and slightly inaccurate, but geared towards astronomers with no machine learning background. If you care about the details, then you should really read more about decision trees and forests of decision trees.)

To get a visual idea of the difference between Random Forest and Logistic Regression, check out the example below, [adapted from the scikit-learn documentation](http://scikit-learn.org/stable/auto_examples/classification/plot_classifier_comparison.html#sphx-glr-auto-examples-classification-plot-classifier-comparison-py). (For the purpose of the example, Linear SVM is close enough to Logistic Regression) 

![classifier-example](https://raw.githubusercontent.com/yluo54301/dwarf_photo-z/master/misc/linkable_images/2017_06/2017_06_12-classifier_examples.png)


# Results
Summary plots given below; for more details, check out [the classifier comparison notebook](https://github.com/yluo54301/dwarf_photo-z/blob/master/dwarfz/catalog_only_classifier/classifier_comparison.ipynb).
## Completeness
![Completeness as a function of number of objects per sq. deg. for each algorithm](https://github.com/yluo54301/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_12-completeness_vs_density.png?raw=true)

## Purity
![Purity as a function of number of objects per sq. deg. for each algorithm](https://github.com/yluo54301/dwarf_photo-z/blob/master/misc/linkable_images/2017_06/2017_06_12-purity_vs_density.png?raw=true)

# Summary
Random Forest proved to be the best classifier out of the three approaches. At the targeted object density (~1000 objects per square degree) we expect to be able to reach ~80% completeness. We think this is pretty good, given that we've reduced the sample size by ~500x. Still, we'd always be happier if we could be more complete for the same density of objects.
