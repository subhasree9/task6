# task6
In this task, I implemented the K-Nearest Neighbors (KNN) algorithm using the Iris dataset. The aim of this task is to understand how KNN works and how the value of K affects the model performance.
## Dataset
I used the Iris dataset available in scikit-learn.
It contains 150 flower samples with 4 features and 3 different classes.
## What I Did
* Loaded the dataset
* Normalized the features using StandardScaler
* Split the data into training and testing sets
* Trained the KNN model with different K values (1 to 10)
* Found the best K based on accuracy
* Evaluated the model using accuracy score
* Printed confusion matrix and classification report
* Plotted a graph to compare K value vs accuracy
## Observations
* The accuracy changes depending on the value of K.
* Choosing a very small K may cause overfitting.
* Feature scaling is important in KNN because it uses distance.
## Conclusion
This task helped me understand how KNN works based on nearest neighbors and how to choose the optimal K value for better performance.


