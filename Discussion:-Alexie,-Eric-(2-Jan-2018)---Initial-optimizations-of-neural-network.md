# Overview
## Where we left off in Fall 2017: 

I had a basic implementation of a neural network, but had not tried optimizing the architecture or hyperparameters.  Here is a sample ROC curve without many changes:

[add bad roc curve]
[add bad pr curve]

## Update
Those results are fairly weak, so I have been trying to improve things. 

The main things I have tried:
 - Improving the data augmentation to allow arbitrary rotation of images (not just flips in x/y).
 - Adding/removing convolutional layers
Testing different options for the optimizer (learning rate, momentum, etc)
In addition to a number of other smaller tweaks

I have already seen some progress:

[add good roc curve]

[add good pr curve]

But while getting that improvement, I found that I need a good way to keep track of whether a change improved things.  There are a number of different parameters you can tweak, and you can find a set of parameters that optimize it, but it is hard to isolate what made the difference.  So I will think of a good way to log it.

# Ideas
 - A table on the wiki with:
    - Before + after images of the performance + learning curves
    - Key validation metrics (AUCs, accuracy, binary cross-entropy)
        - I probably do not need to truly bootstrap these, but I should make a habit of getting at least 3-5 values pre- and post-change
    - A list of the key parameters
    - The 1-2 primary changes 

Example:


|Description of Change | Metrics (before) | Metrics (after) | ROC plot (before) | ROC plot (after) |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Changed `n_conv_filters` from 8 to 16  | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | [image] | [image] |
| Changed `learning_rate` from .01 to .001  | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | <ul><li>ROC AUC = ...</li><li>Binary Cross Entropy = ... </li></ul> | [image] | [image] |

# Problems I have experience in the past.
1) It can be hard keeping the table and hyperparameter search systematic. As we come up with new ideas to test, it keeps adding extra dimensions. This is why I am thinking of simply having a column of "what changed" rather than a column for each parameter value (like `n_conv_filters`, `learning_rate`, ...)

2) The table can be difficult to search + filter. In practice, I find that the "important" changes are separated my many unimportant changes, so it is difficult to see all of the "important" changes on a single screen without scrolling.

 
# Minor comments
All of my results are stochastic.  Even if I keep the training set and testing set fixed, I still get stochastic results, probably due to the stochastic initialization of weights within the neural network. This noise can be a similar magnitude to (or larger than) the effect from changing a particular hyperparameter. This means I will likely need to run multiple realizations of each set of hyperparameters before I know if a change improved the results.

I am slightly computationally limited now. It takes ~5 minutes to train the network on my desktop. That is not _too_ bad, but starts to add up when I make and test lots of small changes.  So far I have not checked if I am CPU or GPU limited, and I have not tried running it on a cluster (like `hyades`). I am confident I can figure these things out; I simply have not had the time.
