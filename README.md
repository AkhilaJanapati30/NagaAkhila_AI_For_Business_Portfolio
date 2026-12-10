# Applied AI Solutions for Business and Technology<br>

**Name:** Naga Akhila Janapati<br>
**Course:** CIS-5523-HYB2C – Applied AI Solutions for Business and Technology<br>

## Reflection<br>

### What I Learned Across All Modules<br>

Working on these seven projects helped me understand how machine learning works beyond what I had read in textbooks. I started with the California housing dataset, where I compared different regression models and learned how to measure prediction errors. One thing I noticed was that the Random Forest model gave better results than Linear Regression in this project.<br>

The classification project taught me that a high accuracy score does not always mean a model is performing well. Precision, recall, and the confusion matrix helped me understand the mistakes made by a classifier. While working with Support Vector Machines, I learned why scaling the data matters. The decision tree project showed me how individual trees make decisions and how majority voting can be used to combine their predictions.<br>

I found the dimensionality reduction project particularly interesting. PCA helped reduce training time for the SGD classifier, but it did not provide the same benefit for Random Forest. This helped me understand why I need to test an approach rather than assume it will work for every model. I also used t-SNE and other methods to visualize handwritten digits.<br>

In the neural network project, I learned how to build a model using TensorFlow and Keras. I worked with hidden layers, activation functions, learning rates, and early stopping. The last project was different because I worked with text instead of numerical or image data. I learned how to prepare SMS messages and train a model to identify spam.<br>

### Skills I Developed<br>

- Preparing data, scaling features, and splitting datasets into training, validation, and test sets.<br>
- Working with Python, NumPy, Pandas, Scikit-learn, TensorFlow, and Keras.<br>
- Evaluating models using RMSE, accuracy, precision, recall, F1-score, and ROC-AUC.<br>
- Using cross-validation, GridSearchCV, and RandomizedSearchCV to compare and tune models.<br>
- Creating scatter plots, confusion matrices, decision tree diagrams, and training performance graphs using Matplotlib and TensorBoard.<br>
- Reducing features using PCA and visualizing high-dimensional data using t-SNE.<br>
- Building neural networks and preparing text using tokenization, stopword removal, and Bag-of-Words.<br>

### How These Projects Prepare Me for Real-World ML Tasks<br>

One of the main things I learned is that building a model is only one part of a machine learning project. A lot of work goes into understanding the data, preparing it, and checking whether the results make sense. I also learned that choosing a more complex model does not necessarily give better results.<br>

I can apply what I learned to problems such as predicting prices, identifying unusual transactions, classifying documents, and filtering unwanted messages. The projects also gave me practice comparing models based on their accuracy, errors, and training time. If I work on a machine learning project in the future, I now have a better idea of where to start and what to check when the results are not what I expected.<br>

## AI Statement<br>

I used Generative AI as a learning resource while working on these projects. It helped me understand Python code, machine learning algorithms, model parameters, and evaluation metrics. In the classification project, I used AI to generate code for identifying the handwritten digit 3, including accuracy, precision, recall, F1-score, ROC-AUC, and a confusion matrix. AI also helped me understand technical concepts and organize explanations in the project notebooks. I used ChatGPT to help prepare and improve the wording of this README and course reflection. I understand that AI-generated code and explanations need to be checked against the actual notebook results and course material.<br>

## Projects Completed in This Course<br>

### Project 1 – Chapter 1: Machine Learning Review<br>

I worked with the California housing dataset and explored the relationship between median income, location, and house values. I compared Linear Regression, Decision Tree, and Random Forest models using RMSE. The Random Forest mean cross-validation RMSE was approximately 46,938. I also used GridSearchCV and RandomizedSearchCV to explore better parameter combinations.<br>

### Project 2 – Chapter 3: Classification<br>

I used the MNIST handwritten digit dataset to work with binary and multiclass classification. I evaluated classifiers using confusion matrices, precision, recall, F1-score, and ROC curves. I also worked on identifying the digit 3 using AI-assisted code.<br>

### Project 3 – Chapter 5: Support Vector Machines<br>

I trained SVM classifiers using the Wine dataset, which contains three wine classes. I compared LinearSVC before and after feature scaling and worked with a kernelized SVM and hyperparameter tuning. The optimized kernelized SVM achieved approximately 97.78% test accuracy.<br>

### Project 4 – Chapter 6: Decision Trees<br>

I used the moons dataset to train a Decision Tree classifier and tuned its parameters using GridSearchCV. I visualized the tree and trained 1,000 trees on smaller training subsets. I then combined their predictions through majority voting to compare the ensemble with the individual trees.<br>

### Project 5 – Chapter 8: Dimensionality Reduction<br>

I worked with the MNIST dataset and used PCA to retain 95% of the explained variance. I compared Random Forest and SGD classifiers before and after dimensionality reduction. I also compared two-dimensional visualizations using t-SNE, PCA, LLE, MDS, and LDA.<br>

### Project 6 – Chapter 10: Artificial Neural Networks<br>

I built a multilayer perceptron using TensorFlow and Keras to classify MNIST handwritten digits. The model used two hidden layers with ReLU activation and a softmax output layer. I explored learning rates, early stopping, model checkpoints, and TensorBoard to monitor training.<br>

### Project 7 – Chapter 16: Natural Language Processing<br>

I worked with the UC Irvine SMS Spam dataset to classify messages as spam or legitimate messages (ham). I cleaned and tokenized text, removed stopwords, and used CountVectorizer to create a Bag-of-Words representation. I trained a neural network using TensorFlow, evaluated its predictions, and created an interactive SMS classification interface using ipywidgets.<br>

## Link to the Project Notebooks<br>

[Link to Projects on Google Drive](https://drive.google.com/drive/folders/1vfusaioVBBEDtgtb-bGqHRbM0oWcVxQt?usp=sharing)<br>

## Course Materials<br>

The chapter-based notebooks include examples and exercises from Aurélien Géron's [Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (3rd Edition)](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/).<br>
