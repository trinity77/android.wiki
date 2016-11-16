The TensorFlow public Model Zoo is a collection of links to models created by researchers and engineers that use TensorFlow.  These models are maintained by the owners and not the TensorFlow organization.  Please interact with the owners by opening issues or pull requests on their linked repos or other means provided.  

To submit a model edit this wiki and add an entry with links to your repo or other location storing the model and associated details.  When possible use the same structure as the inception model entry below.  


## Model Zoo Models

### Inception in TensorFlow
[ImageNet](http://www.image-net.org/) is a common academic data set in machine learning for training an image recognition system. Code in this directory demonstrates how to use TensorFlow to train and evaluate a type of convolutional neural network (CNN) on this academic data set. In particular, we demonstrate how to train the Inception v3 architecture as specified in:
_[Rethinking the Inception Architecture for Computer Vision](http://arxiv.org/abs/1512.00567)_
Christian Szegedy, Vincent Vanhoucke, Sergey Ioffe, Jonathon Shlens, Zbigniew
Wojna

This network achieves 21.2% top-1 and 5.6% top-5 error for single frame
evaluation with a computational cost of 5 billion multiply-adds per inference
and with using less than 25 million parameters. Below is a visualization of the
model architecture.

[[GitHub repo](https://github.com/tensorflow/models/tree/master/inception)] 

### Next Model