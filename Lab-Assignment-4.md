Team(9)

Hemasree Koganti(15)

Sai Priyanka Gurajada (11)

OBJECTIVE:

Is to determine which model will give more accuracy and less loss for text classification for same learning rate or same hyper parameters.

APPROACH:

1) Implemented the text classification with CNN model using a random text file(positive.txt) as training dataset.
Modified parameters- Learning rate=0.01, number of filters used, embedding dimensions etc..
keeping the same parameters, for different optimizers we observed that RMSPropOptimizer for a given dataset has less loss and more accuracy.

Below are the code and output snippets.

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/code_cnn_text_parameters.PNG)

AdamOptimizer, Learning rate=0.01
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/code_cnn_text_learning_rate_adam.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/text_cnn_output.PNG)

RMSPopOptimizer, Learning rate=0.01
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/text_cnn_output_rms.PNG)

Tensor Flow:

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/cnn_text_accuracy.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/cnn_text_loss.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/cnn_text_graph.PNG)


2) Implemented text classification with RNN model for the same dataset used with CNN model and observed that the optimizers are only considering few words from the input text, resulting in more loss and less accuracy.
Among all the optimizers used AdamOptimizer has more accuracy and less loss

Below are the output screenshots.

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/code_rnn_text_parameters.PNG)

AdaGradOptimizer, Learning rate=0.01
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/output_rnn_adagrad_1.PNG)

RMSOptimizer, Learning rate=0.01
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/output_rnn_rms_1.PNG)

AdamOptimizer, Learning rate=0.01
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/output_rnn_adam_1.PNG)

Tensor Flow:
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/rnn_accuracy.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/rnn_loss.PNG)

3) For the same dataset implemented text classification with both CNN and RNN models and we observed that the loss with CNN model is less when compared to RNN model for same optimizer and learning rate's.

4) Implemented the image classification with CNN model using the traffic dataset from the link below.
"https://www.kaggle.com/jboysen/quick-gz-pandas-tutorial/data?scriptVersionId=1428481 "

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/code_Q4.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/4Q_observations.PNG)

Tensor Flow:

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/cnn_image_scalar.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab4/Documentation/cnn_image_graphs.PNG)
