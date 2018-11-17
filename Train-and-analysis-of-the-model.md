# First block: Train and analysis of the model:

**To be able to run the code in your computer, the data set file should be downloaded and place it in a folder called data.**

This block creates and analyses the performance of our model. The different steps are described below:
- The data set is downloaded and place it in a folder which should be called data.
- The missing values are checked. In this case, as there are just 2 missing values in "publisher field", no action needs to be taken as this field is not relevant for the creation and analysis of our model.
- The number of each class of news in the data set is count.
- The model is trained and tested. The mean of the accuracy is 0,92, which is considered a good result.
- The confussion matrix is created in order to see the number of True Positives, True Negatives, False positives and False nevatives as well as the recall, the precission and the accuracy.
- Curve ROC.
- Testing a model with some news text.
- Natural Language Processing. The main words of each class is represented in different tables. One for each class.

To see a full detailed of the code and explanations see the [1_News_Classifier.ipynb](https://github.com/paquinho89/TFM/blob/master/1_Classifier.ipynb) (https://github.com/paquinho89/TFM/blob/master/1_Classifier.ipynb)

