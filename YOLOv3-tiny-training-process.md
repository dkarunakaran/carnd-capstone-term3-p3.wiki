**Get the pretrained model**
* Clone darknet github repo
```
git clone https://github.com/AlexeyAB/darknet.git
cd darknet
```
* Change Makefile to compile GPU training
```
vi Makefile
(Change the GPU and CUDANN from 0 to 1 and save it)
```
* Run 'make' command
* Once it's complete, you will be able to run the below command successfully
```
./darknet
```
* Create the folder called 'cfg_traffic'

* Get the content from the below link and store it in the above created folder.
```
Link: https://drive.google.com/open?id=1xc2o8sVKy_gZjZcpZe1-ECIxadreuMsA 
```
* Create folder called 'weights'

* Download the darknet weights trained on imagenet from the below link and saved to above folder.
```
Link: https://pjreddie.com/media/files/darknet53.conv.74
```
**Now we need to prepare the annotated dataset for the training**
* Create a folder called 'data_traffic'
* Download the python file for training dataset preparation from below link and copied to the above folder
```
Link: https://drive.google.com/open?id=1_X0wMVKAIhMrAMDMqY8vAQr7mLuAZNRG
```
* Edit the file to change to point the annotated dataset
* Run the file using python command will generate train.txt and test.txt

**Training**

* Run below command to start the traing process
``` 
./darknet detector train cfg_traffic/traffic_light.data cfg_traffic/traffic_light_yolov3_tiny.cfg weights/darknet53.conv.74 
```
* To test

```
./darknet detector test cfg_traffic/traffic_light.data cfg_traffic/traffic_light_yolov3_tiny.cfg backup/<saved weights> <test image>
```

***

**Please note YOLO v3 expected to have mimimum 20,000 iteration to have a good detection. It takes 5 hrs on AWS GPU(basic one).**

Once it's trained we need to convert the yolo weights to Keras h5 format to use it in the project. The files for the conversion will be added to the repo later.

Reference:

1. https://pjreddie.com/darknet/yolo/
2. https://medium.com/@manivannan_data/how-to-train-yolov3-to-detect-custom-objects-ccbcafeb13d2
3. https://medium.com/@manivannan_data/how-to-train-yolov2-to-detect-custom-objects-9010df784f36


