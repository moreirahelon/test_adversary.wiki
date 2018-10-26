The main subject of this work is to study adversarial noise in deep neural networks (DNNs). Actually, the
challenge is to research how to increase the robustness of DNNs in the presence of adversarial examples.

The first thing to understand is adversarial examples, what they are and how they influence the decisions
of a neural network. Indeed, an image can be subtly modified (in a way that even humans can’t be able to
notice some difference in respect of the original image). In practice, this modification was made by adding
noise in each pixel of the image in the same direction as it’s gradient in relation to loss (using the backward
technique to calculate it).

Despite the fact that the new image looks unaltered for humans, for a neural network it can cause a
misclassification. It’s possible to imagine how dangerous this can be, for example, a person can make
small changes in his face, perhaps with makeup, that can make a facial recognition flawed. Indeed, the real
challenge is to find out how to mitigate this effect in a controlled way.

This report consists of a brief description of all the parts in the neural network, some points more
detailed, and the results of the tests made with adversarial examples.

Finally, this work is an extension of the ideas presented on the article [5] which shows the result for
CIFAR dataset. The main idea is to form graphs in each layer of the DNN that can represent the similarity
between the examples used in the training in order to have an intermediate representation of this images
in each layer. So the idea is to regularize the network in such a way as to prevent large changes between
neighboring layers, that is, making the network somehow smooth.

To summarize this previous work, it tries to control the difference of graph smoothness between the
layers by making the curve of learning more continuous (trying to learn without abrupt changes). This was
shown to create DNNs that are more robust to adversarial examples in a specific dataset. In this work the
challenge was to explore the same concept in different datasets.