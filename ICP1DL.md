Video Link: https://youtu.be/8W_dlk9i8e8

This ICP is to introduce Deep Learning using algorithms related through python programming language. Keras is one of the libraries that are used in deep learning. The first task is to make changes to the provided codes (sequential model), and the change is to add a dense layer (hidden layer). To do that, a line of code add(Dense(30, activation='relu')) was used to fulfilled this change as shown.

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP1DL/screenshot/Task1.png?raw=true) 

In the second task, the dataset was changed and some changes were needed to fit and run this task. The new dataset had a values that contained non numerical values, therefore, a drop features and replace features were applied to fit the data into the sequential model. The result was (nan, 0, 0) which means the data needs more filtering. 

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP1DL/screenshot/task2.2.png)

In this screenshot, it show that the non numerical values were change to 1 and 0 successfully as shown. 

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP1DL/screenshot/Task2.1.png) 

As mentioned in the second task, the result were (nan, 0, 0) which means the data is not ready yet. So a normalization was applied using standardscaler to fix and fit the data into the sequential model to meet its requirements as shown.

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP1DL/screenshot/task3.png)