# User Interface

The YawYaw was designed with simplicity and the user in mind. It features a state of the art convolutional neural network (CNN) model to classify objects in the field of vision. This aids the user in quickly assessing the surroundings in a high pressure environment, truly enhancing the user's awareness.

For the purposes of this demonstration, a database of cat and dog images was used to create a convolution neural network (CNN) model.  This specific type of neural network is widely used for image classification, suiting this technology for the needs of the YawYaw. At the core of a CNN is a neural network, which is a learning framework that consists in multiple layers of artificial neurons, or nodes. Each node is randomly assigned a weighted input data value and passes it into to the activation function to determine an algorithm.  

The network architecture of this CNN was created following  VGGnet structure that is  widely used for object recognition.  The convolutional layer is the building block of a CNN (which can be seen in the code as “...layers.Conv2D...”).  The layers’ consists of a set of learnable filters, or kernels, where in a forward pass each filter is convolved across the height and width of the input volume to produce a two-dimensional map of that filter. Thus, the neural network learns filters that activate when it detects some specific targeted feature of that input. 

To push data into to the neural network, the data had to be sorted and standardized. 

In order to execute the CNN code, the number of epochs and steps has to be defined. Epochs are a hyperparameter that defines the number of times that the learning algorithm works through the entire training dataset; steps are the number of items that are “skipped” through in the set. After running this function, the code iterates through each epoch giving metrics including the training accuracy (acc) and validation accuracy measures (val acc). The accuracy value represents how the model is progressing in learning, whereas the validation accuracy value demonstrates the quality of the model.  

After iterating through the epochs, the values of the training and validation accuracy were plotted to help visualize the precision of the algorithm. 

