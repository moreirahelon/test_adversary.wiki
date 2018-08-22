## Test Adversary in Convolutional Neural Network

Here you can find the code that I worked on during a internship at IMT Atlantique in France (07/2018 - 09/2018). All credits for Mr. Carlos Eduardo Rosar Kos Lassance who implemented the idea and oriented me to improve it.

* ### Adversarial examples (Overview to understand)
    Although some neural networks are really well performed in recognition of images, it's possible subtly modify the data (in a way that even humans can't notice) for make the nn misclassifies all the images.

    The way used here to generate the examples adversaries:
        Applying a noise in a distribution gaussienne in the direction of the gradient for each pixel in image..
        It was choose to apply the noise in half of the training data

* ### The model
    The neural network is implemented in models/preact_resnet.py and the scheme below describes how it is made.

* ### The data images
    * CIFAR10 and CIFAR100:
The images are transformed in a tensor and then are normalize. Each channel (RGB) pass through a normalization different (mean and standard deviation).

    * SVHN: