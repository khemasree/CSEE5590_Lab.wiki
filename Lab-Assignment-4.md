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

2) Implemented text classification with RNN model for the same dataset used with CNN model and observed that the optimizers are only considering few words from the input text, resulting in more loss and less accuracy.
Among all the optimizers used AdamOptimizer has more accuracy and less loss
Below are the output screenshots.

3) For the same dataset implemented text classification with both CNN and RNN models and we observed that the loss with CNN model is less when compared to RNN model for same optimizer and learning rate's.

4)Implemented the image classification with CNN model using the traffic dataset from the link below.
"https://www.kaggle.com/jboysen/quick-gz-pandas-tutorial/data?scriptVersionId=1428481 "


