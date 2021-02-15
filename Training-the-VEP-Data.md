To train a model, make sure that you have you have **Cuda**, **Cudnn** and **OpenCV** properly installed.

Check [this](https://github.com/dice-group/VEP/wiki/Setup-OpenCV) tutorial before start.

To train the data, you gonna need the **darknet** framework. Please clone it:
```
git clone https://github.com/AlexeyAB/darknet
```

and follow the instructions to build it.

After that, copy **setup_training_darknet.sh** into the darknet folder. This will setup the VEP models and training data.

Each *.cfg file represents a model with different input resolution size.

The input resolution determines the number of pixels that will be passed into the model to learn and predict from. A large pixel resolution improves accuracy, but trades off with slower training and inference time. Larger pixel resolution can help your model detect small objects.

To start training, use the command below: 

```
./darknet detector train vep/obj.data vep/yolov4-vep_256.cfg vep/yolov4.conv.137
```
