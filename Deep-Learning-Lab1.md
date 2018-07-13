
## Program-1

Implemented logistic regression with "Load Breast Cancer" dataset  imported from sklearn datasets. Set seed value so that it generates random values every time.Used sigmoid and reduce mean function to calculate the loss.

Used RMSProp Optimizer, Adam Optimizer, GradientDescent Optimizer, Adagrad Optimizer for different learning rates and number of steps to evaluate the accuracy rate of the algorithm.

### Observation:
For RMSPropOptimizer, with learning rate 0.0001 we got accuracy of 87 %. Below are the detailed observations with different learning rates.

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Observation_1.PNG)

Dataset:

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.Load%20breast%20cancer%20dataset.PNG)

### GradientDescentOptimizer, Learning rate-0.0001
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.0001%2C%20GradientDescentOptimizer%20output.PNG)
### GradientDescentOptimizer, Learning rate-0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.1%2C%20GradientDescentOptimizer%20output.PNG)

### RMSPropOptimizer, Learning Rate-0.0001 
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.0001%2C%20RMSPropOptimizer%20output.PNG)
### RMSPropOptimizer, Learning Rate-0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.1%2C%20RMSPropOptimizer%20output.PNG)

### AdaGradOptimizer, Learning Rate-0.0001
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.0001%2CAdagradOptimizer%20output.PNG)
### AdaGradOptimizer, Learning Rate-0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.1%2CAdagradOptimizer%20output.PNG)

### AdamOptimizer, Learning Rate-0.0001
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.0001%2CAdamOptimizer%20output.PNG)
### AdamOptimizer, Learning Rate-0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/1.LR-0.0001%2CAdamOptimizer%20output.PNG)

### TensorFlow 

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Tensorflow1.PNG)

# Program-2

Implemented the word embedding's with new text file and changed a few hyper-parameters like learning rate, no. of steps, embedding size, batch size. 

Checked the average loss using all the optimizer's and found that GradientOptimizer with learning rate 0.2, no. of steps 50 ,batch_size 200 and embedding_size 250 has less average loss.

Below are the observations:

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Observation_2.PNG) 

Code Snippet:

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Program2%2C%20Making%20zip%20file%20directory%20and%20providig%20path%20to%20it.PNG)

### OutPut:

### Adam Optimizer, Learning rate-0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Program-2-Learning%20rate-0.1%2C%20Adam%20Optimizer.%20output%20PNG.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Program-2-Learning%20rate-0.1%2C%20Adam%20Optimizer.PNG)

### Gradient Optimizer, Learning rate- 0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/GradientDescent%2CLearning%20rate-0.1%2C%20output.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/GradientDescent%2CLearning%20rate-0.1%2C%20graph.PNG)

### AdaGradOptimizer, Learning rate- 0.1
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/AdagradOptimizer%2CLearning%20rate-0.1%2C%20output.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/AdagradOptimizer%2CLearning%20rate-0.1%2C%20graph.PNG)

### RMSProp Optimizer
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/RMSProp%20Optimizer%2CLearning%20rate-0.1%2C%20output.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/RMSProp%20Optimizer%2CLearning%20rate-0.1%2C%20graputput.PNG)

### Low average loss is for Gradient Optimizer with learning rate 0.2
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/2)LR-0.2%2C%20GradientDescentOptimizer%20output.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/2.LR-0.2%2C%20GradientDescentOptimizer%20graph.PNG)

### TensorFlow
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/DL/DLLab3/Documentation/Tensorflow2.PNG)