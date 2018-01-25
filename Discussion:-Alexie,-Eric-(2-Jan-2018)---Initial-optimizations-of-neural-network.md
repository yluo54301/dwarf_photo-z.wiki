# Overview
## Where we left off in Fall 2017: 

I had a basic implementation of a neural network, but had not tried optimizing the architecture or hyperparameters.  Here is a sample ROC curve without many changes:

![worse, initial ROC curve](https://github.com/egentry/dwarf_photo-z/raw/master/misc/linkable_images/2018_01/ROC_bad.png)

Those results are fairly weak, so I have been trying to improve things. 

## Update

The main things I have tried:
 - Improving the data augmentation. It now allows arbitrary rotation of images (not just flips in x/y).
 - Adding/removing convolutional layers
 - Testing different options for the optimizer (learning rate, momentum, etc)
 - Many smaller tweaks

I have already seen _some_ progress:

![better ROC curve](https://github.com/egentry/dwarf_photo-z/raw/master/misc/linkable_images/2018_01/ROC_better.png)

But while getting that improvement, I found that I need a good way to keep track of whether a change improved the results.  There are a number of different parameters you can tweak, so after many changes I might be getting better results, but it is hard to know _which change_ led to the better results.  This means I should think of a way to log my changes and the effects of those changes.

# Idea
A table on this wiki, with the following columns:


|Description of Change | Metrics (before) | Metrics (after) | ROC plot (before) | ROC plot (after) |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Changed `n_conv_filters` from 8 to 16  | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | [image] | [image] |
| Turned off image rotations of arbitrary angles  | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | [image] | [image] |

I have since implemented a form of this table at: https://github.com/egentry/dwarf_photo-z/wiki/DNN-Optimization-Log

# Problems I have experience in the past.
1) It can be hard keeping the table and hyperparameter search systematic. As we come up with new ideas to test, it keeps adding extra dimensions. This is why I am thinking of simply having a column of "what changed" rather than a column for each parameter value (like `n_conv_filters`, `learning_rate`, ...)

2) The table can be difficult to search + filter. In practice, I find that the "important" changes are separated by many unimportant changes, so it is difficult to see all of the "important" changes on a single screen without scrolling.

 
# Minor comments
All of my results are stochastic.  Even if I keep the training set and testing set fixed, I still get stochastic results, probably due to the random initialization of weights within the neural network and the stochastic gradient descent. This noise can be greater than or approximately equal to the effect from changing a particular hyperparameter. This means I will probably need to run multiple realizations of each set of hyperparameters before I know if a change improved the results.

I am slightly computationally limited now. It takes ~5 minutes to train the network on my desktop. That is not _too_ bad, but starts to add up when I make and test lots of small changes.  So far I have not checked if I am CPU or GPU limited, and I have not tried running it on a cluster (like `hyades`). I am confident I can figure these things out; I simply have not had the time.
