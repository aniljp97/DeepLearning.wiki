From the source code, the only changes I made to the model was adding 2 more hidden layers for a total of 4.  Saw a slight increase in accuracy of training and validation and decrease of loss in both as well.

![](https://github.com/aniljp97/DeepLearning/blob/master/ICP-2/Screen%20Shots/SC-3.png)

After that I changed all the 4 RELU activated layers to TANH activation.  This saw no noticeable difference in accuracy and some increase in loss.  
Then removed scaling of the data and saw decrease in accuracy and large increase in loss, especially in the validation. 

Here are the results:
![](https://github.com/aniljp97/DeepLearning/blob/master/ICP-2/Screen%20Shots/SC-1.png)

I plotted the results of the train and validation accuracy and loss of 5 image.  

![](https://github.com/aniljp97/DeepLearning/blob/master/ICP-2/Screen%20Shots/SC-4.png)

Here are the results:
![](https://github.com/aniljp97/DeepLearning/blob/master/ICP-2/Screen%20Shots/SC-2.png)

[Video Run-through](https://github.com/aniljp97/DeepLearning/blob/master/ICP-2/Videos/ICP-2.mp4)