YouTube Link:
https://www.youtube.com/watch?v=HbC8LBabWNo&feature=youtu.be

Team-9:
Sai Priyanka Gurajada, ID:11
Hemasree Koganti, ID:15

1) Pick any dataset from the dataset sheet in the class sheet and make one prediction model using your imagination with Linear Discriminant Analysis*.
a. In the report provide convincible explanations about the difference between Logistic Regression and Linear Discriminant Analysis.

Differences:
Discriminant Analysis can be applied when dependent variable had two or more category/groups and these categories/groups should be mutually exclusive.

In logistic regression analysis, dependent variable should be dichotomous and its probability or odds will be modeled based on the combination of predictors. It makes weaker assumptions about the predictors and is in this sense semi-parametric.

Approach:

The model is defined and trained over the training data.Predicted the value of Y from training set and applied Linear discriminant analysis

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab1a_code.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/icp1a.PNG)

2) Implement Support Vector Machine classification

The dataset is loaded and split into two parts. 20% of data is considered as test set  and remaining is taken as training data. Then SVM model is applied with linear kernel and RBF kernel and model is fit with training data. From the results its shown that RBF kernel has high accuracy rate compared to Linear kernel

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab2a_code.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab2a.PNG)

3) Open the file with read mode and divide the sentences from each line into tokens. Then lemmatization can be done by using the parts of speech. Lemmatization normalizes the words to the nearest form. The bi-grams are generated and sentences with top five bi-grams are found by using all the predefined functions.

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab3a_code.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab3a.PNG)

4) The dataset is divided into test and train datasets. Considered random points as neighbors and predicted the output values from given training values and predicted the accuracy using test dataset

![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab4a_code.PNG)
![](https://github.com/khemasree/CSEE5590_Lab/blob/master/Lab2/Documentation/lab4a.PNG)