We are using YOLOv3-tiny model to predict the state of the light. In order to accurately predict, we just need at least a decent amount of dataset.   

** Please do it this activity for simulator and carla data separately.**

1) Collect the various images of traffic lights with different states(**use 'jpg' format**).
2) Resize all the images to 416x416(YOLOv3-tiny expected that size) if the image is not in that size.
3) Clone the repo https://github.com/tzutalin/labelImg 
4) Follow the instruction to install the dependent libraries.
5) delete the content of the file(data/predefined_classes.txt) and add below classes(please do not change order):
```
Red
Green
Yellow
```
6) Once you run the tool, there is an option to select the YOLO mode. This is important and we expected have txt file for each image after the annotation.
7) Try to fit the each traffic light in bounding box.Typically there will be three traffic light, so three bounding boxes. A sample image of data annotation is in the below link.

eg: https://drive.google.com/open?id=1ZCBC8TgEQ8iIhqEV5M198DHwSckXHbuY





  
