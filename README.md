# logistic regression showcase 


This notebook trains a Logistic Regression model to classify messages as either "spam" or "ham" (not spam).
the following steps are used 

    1. Data Loading and Preparation: The code loads a dataset containing messages and their labels (spam or ham). It then cleans the data by handling missing values and selecting the relevant columns.
    2. Feature Engineering: New features are created from the message text, such as message length, word count, and average word length. These features help the model learn patterns in the data.
    3. Text Processing: The message text is processed using techniques like tokenization (splitting messages into words), removing common words (stopwords), and converting the text into a numerical representation using TF-IDF (Term Frequency-Inverse Document Frequency).
    4. Model Training: A Logistic Regression model is trained on the processed data. Logistic Regression is a common algorithm for binary classification tasks like spam detection.
    5. Evaluation: The trained model is evaluated on a separate test set to measure its accuracy in classifying new messages.
    6. Interactive Prediction: Finally, the notebook includes a function to allow you to enter a message and get a prediction from the trained model.

    
the link to the notebook: https://colab.research.google.com/drive/1bIwH70T_zrW3vm050LWdhXvLdr9znB2_?usp=sharing

link to the csv file: https://spam-a2bb46.tiiny.site

the following project has 2 steps to be done when opening the notebook,
since the notebook will be opened on different machine
the csv file on author's pc will not be opened on other users so 
download the csv file and upload it and if any variation are to be made 
it would the path address on the notebook at max.





# Performing various types of EDA Methods in pyspark 


this notebook contains various methods of how to eda and with different graphical representation for better understanding 

These initial cells are setting up the environment and preparing a small dataset to demonstrate some basic Spark DataFrame operations. The subsequent cells that are not currently visible likely perform various transformations and actions on this data.

link to the notebook : https://colab.research.google.com/drive/1sbUIZ17IIxLOjyyhez7plSNKYEodl7ed?usp=sharing








# performing data preprocessing and EDA in pyspark:

    1. Initial Setup: It starts by importing necessary PySpark modules and creating a SparkSession.
    2. Data and Schema Definition: It defines a list of employee data and a schema to structure this data.
    3. DataFrame Creation: It creates a Spark DataFrame from the data and the defined schema.
    4. Handling Missing Values: It calculates the mean age and salary and then fills the missing values in the 'age' and 'salary' columns with these calculated means.
    5. Feature Engineering: It uses StringIndexer and OneHotEncoder to convert the categorical 'gender' column into a numerical representation suitable for machine learning models.
    6. Data Visualization: Finally, it generates histograms to visualize the distribution of 'age' and 'salary' using Matplotlib.

The link to the notebook: https://colab.research.google.com/drive/11uqlOaqe9nszfc3Oef-xKvode9cbAfaK?usp=sharing

