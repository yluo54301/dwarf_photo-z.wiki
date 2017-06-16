Is the training sample balanced? How many dwarfs versus non dwarfs? Our training set is approximately 1/3 dwarfs, 2/3 non-dwarfs

Marc was using roughly 8000 galaxies for the training. Had to use data augmentation. But you never know how it will converge, depends on the problem.

There is no rule of thumb for how to determine the size of the training sample. Although, it probably works better in general with larger training sets.  Can converge quickly for images that look simple.

To get "larger" training sets: Use data augmentation tricks. We're already using image rotations. Marc suggested we could also add a bit of noise. He suggested using a [noise layer](https://keras.io/layers/noise/) early in the network, rather than adding the noise by hand. Also make sure you choose a noise that is similar to the real noise -- too small and it does nothing; too large and your training on pure noise.

Use a testing sample to look for over-fitting. Make sure the accuracy looks similar between the two samples. You'll know you've started to overfit when the training error keeps decreasing, but the testing error starts increasing.

In the training phase: to avoid over fitting. Can randomly remove some neurons. “drop outs”. Not all the neurons are seeing the same images. Can help with the overfitting. (We've already implemented this, but we might want to increase the dropout fraction to as much as 50% if we experience overfitting.)

Question about the candels morphology paper: why use jpeg instead of PNG? No good reason. Can try both. Have used fits images more recently and it works fine. For example, use the CNN to estimate sersic indices and sizes. (Also, I think it was partially because the CANDELS morphology paper used Galaxy Zoo-like participants looking at jpegs to creating a training set, so using jpegs as inputs was most representative)

The images needs to be normalized. Problem is that the dynamic range is huge in the fluxes. The CNNs like to have images with similar dynamic range. Eric is using an arcsinh to deal with this. For the JPEGS, marc used a power law. (Note: we probably want a reasonably small dynamic range, but we probably don't want to completely normalize to a [0,1] interval. That loses overall magnitude information, which is pretty important to us.)

Marc:
- make sure you don’t overfit.
- you are using a simple network. Good to start with something simple and see how it goes.
- if it doesn’t converge, then need to start playing around with the network, e.g., reduce the learning grade
- if it doesn’t converge, can also try putting through a network, without augmentation, gives a first answer, then do it again with data augmentation, can help it get more into the “right point”.
- keep a test sample to test for over fitting. Check that the test sample has the same completeness purity. The training is better by definition.

Marc: the network provides a probability as the output. Check the probability distribution of the testing and training. If it's over-confident (and/or wrong), then that's a sign of overfitting.

Marc: it starts to be slow when you use large sample (specifically reading it in is the limiting step, not applying the model). Are you using the CPU or the GPU on your laptop? Eric, I don’t know which one the laptop uses. The convolutions are faster in the GPUs. These operations work better on the GPUs. They are designed for processing images.

Marc: the part that is computationally expensive is the training phase.  If it's taking too long to converge while training, one approach you could try is using a "warm start" -- train for a few batches *without added noise*, so that the network will quickly get into the right region of parameter space. Then turn the added noise back on, so that the final model won't be overfit.

Us: We're estimating reading in the full dataset will be the slowest stage, but that's because we don't yet have a good estimate for how long it'll take to train

Marc: I can send you a script that goes into the different layers, and shows the activation that maximizes those laters. This can see what the neurons are "looking" for. Eric: That'd be helpful; I have a simple version running, but it gives some funny results.

Meetings with google.
 - It'll be happening later in the summer (mid July?). He'll try to keep us in the loop