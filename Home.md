# LAB 2 REPORT
## TEAM MEMBERS:
Alekhya Thangallapelly: 01
Srujan Reddy Tirupally: 21

## INTRODUCTION:

Neural networks,which helps to learn observational data.Deep learning has incredible arrangement of procedures for learning in neural systems. In this we will apply some concepts deep learning and neural network like logistic regression,CNN, LSTM, RNN, autoencoder etc, for solving below problems.

## OBJECTIVE:

Main objective is to use ML concepts such as word embedding, neural network, auto encoders etc the concepts Python deep learning we will solve below given tasks.

* As for first task we have built a sequential model using keras to implemented Linear Regression with a new data set.
a.Show a graph:
b.Plot the loss and changes and report the changes for each case
1. Learning rate
2. batch size
3. optimizer
4. activation function

* Implement Logistic Regression on following dataset 
* Implement the image classification with CNN model on anyone of the following datasets
* Implement the text classification with CNN model on the following movie reviews dataset
* Implement the text classification with LSTM model on the following movie reviews dataset.
* Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.
* Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code.

## Generalised Approach

*selecting a dataset

*choosing rows amd columns

*applying required model like keras sequential model

*then we add activation layers like "relu","softmax".

*The optimizer we used is SGD() with different rate

*we take different no of epochs and batch sizes for different 
hyperparameters

### 1.For implementing Linear Regression we are building a sequential model

changing results in each case(learning rate,potimizer,batch size,activation size).

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/1_output.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/1_notmal.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_activation.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_batchsize.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_lr.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_sigmoid.JPG)


### 2. LOGISTIC REGRESSION

*Heart dataset has been used.

*We used 3 dense layers with relu and sigmoid as activation functions.

*we used adam optimizer and epochs 30.

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_code.JPG)

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_normal.JPG)

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_real_batchsize.JPG)

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/2_real_optimizer.JPG)

### 3. IMAGE CLASSIFICATION(CNN MODEL).

*Training and validation folders are in dataset
CNN model and used softmax activation function.

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/3_code.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/3_output.JPG)


### 4. TEXT CLASSIFICATION(CNN MODEL)


*Loading the datasets

*sentiment column is added to dataset.

*seperating the datasets.

*model is builded and convolutional layers are added.

*Loss and accuryacy is visualized.


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/4_code.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/4_output.JPG)


### 5. TEXT CLASSIFICATION(LSTM MODEL)


*We clean dataset and tokanize sentences

*padding is done.

*create model and adding LSTM hidden layers.

*count of no of epochs.

*Visualize the curve.


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/5_code.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/5_output.JPG)


### 6. COMPARING RESULTS OF CNN AND LSTM models

Task 4 and Task 5 results.

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/4_output.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/5_output.JPG)


### 7.AUTOENCODERS ON MNIST DATASET

*setting all dimesions for input,encoder and decoder

*autoencoder model is fitted and encoding,decoding is plotted.

![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/7_code.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/7_output1.JPG)


![](https://github.com/alekhyathangallapelly97/python-lab2/blob/master/Screenshot/7_output2.JPG)


### conclusion

We learned how to apply deep learning concepts and algorithms to draw beautiful insights from data and predict the output. By performing all the tasks we got hands on experience on Python and deep learning concepts.