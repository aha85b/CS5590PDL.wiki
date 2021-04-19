Video link: https://youtu.be/STej-5BM-mA


1. Follow the instruction below and then report how the performance changed.(apply all at once)
•	Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
•	Dropout layer at 20%.
•	Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
•	Max Pool layer with size 2×2.
•	Flatten layer.
•	Dropout layer at 20%.
•	Fully connected layer with 1024 units and a rectifier activation function.
•	Dropout layer at 20%.
•	Fully connected layer with 512 units and a rectifier activation function.
•	Dropout layer at 20%.
•	Fully connected output layer with 10 units and a Softmax activation function

Did the performance change? Yes, there are improvement

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP4DL/screenshot/task2.pdf) 

2. Predict the first 4 images of the test data using the above model. Then, compare with the actual label for those 4 images to check whether or not the model has predicted correctly.

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP4DL/screenshot/Screenshot%202021-04-19%20at%2001.50.13.png)
![](https://github.com/aha85b/CS5590PDL/blob/main/ICP4DL/screenshot/Screenshot%202021-04-19%20at%2001.50.03.png)
![](https://github.com/aha85b/CS5590PDL/blob/main/ICP4DL/screenshot/Screenshot%202021-04-19%20at%2001.49.55.png)

3. Visualize Loss and Accuracy using the history object

![](https://github.com/aha85b/CS5590PDL/blob/main/ICP4DL/screenshot/Screenshot%202021-04-19%20at%2001.49.43.png)

Bonus Question
Program the question 2 using the saved model (.h5 model)
![](https://github.com/aha85b/CS5590PDL/blob/main/ICP4DL/screenshot/bouns.png)