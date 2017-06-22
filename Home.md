python_ml_Iris uses these classification techniques to classify a given species from Iris dataset:
KNN, Naive Bayes, Support Vector Machines (polynomial) and Logistic Regression. The output from these are shown below:


![KNN Classification Boundary](https://github.com/coderarchitect/python_ml_Iris/blob/master/Classification-KNN.JPG)
![Logistic Regression - Classification Boundary](https://github.com/coderarchitect/python_ml_Iris/blob/master/Classification-LogisticRegession.JPG)
![Naive Bayes](https://github.com/coderarchitect/python_ml_Iris/blob/master/Naive%20Bayes-Gaussian.JPG)![Support Vector Machine](https://github.com/coderarchitect/python_ml_Iris/blob/master/Classification-SVM.JPG)

Accuracy values are as follows:
 - Naive Bayes: 0.9
 - KNN: 0.9
 - Logistic Regression: 0.9
 - SVM: 1.0

Training/Test split is 140/10 out of the total of 150 rows. 
So, basically these models classify data in test set quite accurately, though SVM has the highest accuracy.
KNN uses 15 nearest neighbors in this case and is a bit wiggly. 

In source file IrisDataModelClassification.py, it is pretty simple to add more classifiers through code to this dataset:
* 1. Create a new classification model (line ~78-81).
* 2. Include (append) your classification model instance to the 'fittedModels' list on line 86.
* 3. Include (append) title for the newly included model in 'titles' list, corresponding to the order in the 'fittedModels' list

Go ahead and try out other classification models to the code.