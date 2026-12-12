Summary:

This program uses a ResNet50 RCNN neural network model trained to identify images of fruit(s) inside of a image, and then creates a box with a label of what each fruit is around that fruit in a copy of the inputted image. These files detail the steps to accomplish this.

File Info:
1) ResNet_Testing_Basic_Image_Identification.ipynb - testing ResNet50's standerd image detection of identification of images

2) ResNet_Testing_Counting_Amounts.ipynb - testing ResNet50 and fastercrnn to count the amount of targeted objects in one image

3) ResNet_Creating_Bounding_Boxes.ipynb - combining both of these process to create a new image with all the types of fruit in an image with boxes surrounding each fruit

4) ResNet_Training_Model.ipynb - how to train on your own set of data, to use instead of pretrain weights of ResNet50

5) dataset.zip - a dataset just containing one catagory of images "apple" to be used in ResNet_Training_Model.ipynb

6) images.zip contains images of fruit to test with the code
