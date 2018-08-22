To use the model for inference, we convert yolo weights to h5 format so that it can be loaded using keras. 

Steps:
1. Follow the instruction at https://github.com/qqwweee/keras-yolo3
2. after converting from yolo weights to h5 format, you can test the file using the tool provided in the above repo.
3. Udacity capstone project is using python2 and the above repo code to load the h5 file is in python3. So the code has been modified to suite with python2 to do the prediction in this repo. You can find the code in tl_detector node.  

```
config = tf.ConfigProto() 
config.gpu_options.per_process_gpu_memory_fraction = 0.3 
set_session(tf.Session(config=config)) 
self.sess = K.get_session()
```