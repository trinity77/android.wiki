# TensorFlow Model Zoo

The TensorFlow public Model Zoo is a collection of links to models created by researchers and engineers that use TensorFlow.  These models are maintained by the owners and not the TensorFlow organization.  Be aware that the licenses for use may very.  Interact with the owners by opening issues or pull requests on their linked repos or other means provided in the entries.

To submit a model edit this wiki and add an entry with links to your repo or other location storing the model and associated details.  When possible use the same structure as the inception model entry below.  


## Models

### Inception V3
Code in the linked repo demonstrates how to use TensorFlow to train and evaluate a type of convolutional neural network (CNN) on the academic data set [ImageNet](http://www.image-net.org/). The code demonstrates how to train the Inception v3 architecture as specified in _Rethinking the Inception Architecture for Computer Vision_ ([arXiv:1512.00567v3](http://arxiv.org/abs/1512.00567))

This network achieves 21.2% top-1 and 5.6% top-5 error for single frame
evaluation with a computational cost of 5 billion multiply-adds per inference
and with using less than 25 million parameters.  
[[GitHub repo](https://github.com/tensorflow/models/tree/master/inception)]


### SyntaxNet: Neural Models of Syntax
A TensorFlow implementation of the models described in _Globally Normalized Transition-Based Neural Networks_ ([arXiv:1603.06042](https://arxiv.org/abs/1603.06042))

As of OCT 2016 Parsey models are available for 40 languages trained on Universal Dependencies datasets, with support for text segmentation and morphological analysis.  
[[GitHub repo](https://github.com/tensorflow/models/tree/master/syntaxnet)]

### Next Model