# Animal-Vehicle collision detection with path projection

# Section 1: Goal Statement

We propose to build an Android Application using computer vision and deep learning algorithms to predict animal-vehicle collision. 

The App will use the mobile phone or any camera mounted on a vehicle to take images on the road. The images will be processed per frame to detect any animal on road and will show the probability of animal-vehicle collision. The main objective of the model will be to first recognize the animal in the image and try to project the path where it is headed. If their path collides with the path of vehicle, there is a collision. In that case, path projections and the probability of collision can be highlighted to warn the driver to slow down and avoid collision. 

We will be considering four classes of animals namely dog, cow, deer and pig for training the model. Our model will also have the assumption of a single animal in the image. In order to create leveled images for training we will be using a tool called "point_tool"(https://github.com/Mayur619/point_tool). We will use object detection algorithms such as SSD or YOLO to first identify the animal in the image and then use the path projection algorithm to project the path of animal.


## Section 1.1 INPUT
Input to the System will be an image taken from the app using the phone or any camera mounted on the vehicle dashboard. We consider the photos images taken in daylight. Their should be single animal in the image to be detected.


![deer_on_road](https://user-images.githubusercontent.com/38041438/97117254-a3f15980-16bf-11eb-9ddb-257b21ec9135.jpg)

## Section 1.2 Output
A typical output would be a bounding box around the animal, animal name and its projected path shown by arrow in a particular direction.
 


![output](https://user-images.githubusercontent.com/25664250/97812590-179ee380-1c37-11eb-807a-de5093915c5e.png)

# Section 2: Development requirements

* Target SDK Version : API 29 <br/>
* Min SDK Version : API 23 <br/>
* Android : 6.0+ <br/>
* OpenCV : 3.43 <br/>
* Virtual testing device : Nexus 6P <br/>
* Physical testing device : OnePlus 7 Pro <br/>
* On-device Model Inference  : [Tensorflow Lite](https://www.tensorflow.org/lite/)  <br/>
* Training requirements : Tensorflow 2.0 <br/>
* Development Tool : Anaconda <br/>

Furthermore, following are the required dependencies for android application:-

implementation('org.tensorflow:tensorflow-lite:0.0.0-nightly')

implementation('org.tensorflow:tensorflow-lite-support:0.0.0-nightly')


# Section 3: Algorithms
## Section 3.1: Overview
The algorithm that we are proposing for collision detection follows a two-phase approach. First being animal recognition with object detection framework which is followed by second component which is path projection. The image is either fetched by camera or any external source (from filesystem). Following image illustrates overview of all the main components of proposed system. We plan to resize input image to the resolution of 512 X 512 since it is a native resolution accepted by YOLO V3. The model will not work when multiple animals are present in a single image.
![Overview](https://user-images.githubusercontent.com/25664250/96076428-2b3e0200-0e62-11eb-91f2-1edcf1004e8c.jpeg)

## Section 3.2: Object detection framework
#### **YOLO**:
YOLO defines the object detection problem as a regression problem and proposes to spatially separate the bounding boxes and the associated class probabilities. Using a single convolutional neural network, YOLO predicts the class and class probabilities directly from full images in one evaluation. YOLO base network runs at 45 fps with no batch processing on a GPU, hence rendering it more suitable for real-time applications using CNNs. YOLO outperforms the Fast R-CNN; it makes less than half the number of background errors. YOLO is quite applicable to new and unexpected inputs due to its highly generalizable representation of the object. However, the tradeoff in YOLO is that of speed versus accuracy: good speed is achieved by lowering the accuracy levels.

We are going to use the YOLO object detection technique in our project. It will able to detect medium and large size objects in the frame. Below image is the output of the YOLO technique.

![yolo_](https://user-images.githubusercontent.com/26719418/96288497-617d9d80-0f98-11eb-9aa5-a3f33361f3cf.png)



## Section 3.3: Intermediate image generation
As per the [x-coordinate, y-coordinate, height, width] estimated by object detection framework, bounding box will be drawn on the image with the help of OpenCV. Furthermore, on the top of bounding box, we will have a label predicting species of animal. This only constitues the identification of animal. Separated CNN model will be used for path projection.

## Section 3.4:Path projection
To project path of the animals, we will be using normalized co-ordinates. Given an image, bounding box and label, the CNN model will be used to predict orientation as well as normalized co-ordinates of the path. The path is predicted from the front legs of the animal. Normalized co-ordinates help in deciding angle of path.

The output of model will be 3-dimensional vector:

_[orientation, normalized_x, normalized_y]_

Orientation will be a vector of one-hot encoded values. Therefore, prediction of orientation is modelled as classification problem. Moreover, normalized_x and normalized_y can be considered as another output of the same network and it is modelled as regression problem. As we have multiple outputs of the same network, functional API would be better choice than Sequential API.

We plan to use transfer learning (Either EfficientNet or MobileNet) with Keras functional API for training the model.

### Dataset
We were not able to find any ready to use dataset. We are collecting images of animals on road. Furthermore, we have created a tool to annotate direction and point for prediction of path [[1]](https://github.com/Mayur619/point_tool). 

Following are the classes of animals which we are considering:
1. Dog
2. Cow
3. Bear

After annotating all the images, we will have output as shown below in the screenshot:-
![](https://user-images.githubusercontent.com/25664250/97122300-25f27a00-16e2-11eb-9f16-9abc82e5d717.png)

Orientation values are mapped as follows:

0 -> left

1 -> right

2 -> far

3 -> near


Preprocessing steps include, conversion to grayscale and resizing to 512 X 512. Data augmentation techniques such as zooming in and out, rotation can be used. In the case where rotation is used, we need to invert orientation and normalized co-ordinates as:

_normalized_x = 1 - normalized_x_

_normalized_y = 1 - normalized_y_

## Section 3.5: Visualization
Before plotting anything on the image, normalized co-ordinates needs to be scaled up with following formula:

_x = normalized_x * width_

_y = normalized_y * height_

In this phase, we are essentially combining the output of Object detection and Path projection to visualize it on the top of input image. Scaled co-ordinates are plotted on the image with [OpenCV Toolkit](https://docs.opencv.org/2.4/doc/tutorials/introduction/android_binary_package/android_dev_intro.html). ImageProc class of the OpenCV toolkit is really helpful here in performing some of the essential image transformation operations such as resizing with resize() and drawing bounding boxes with boundingRect(). This is accomplished with the help of the Canvas object which renders OverlayView. Furthermore, path projection will be indicated by drawing line from one of corners of bounding box to targeted point in the image with line() method. Corner of bounding box from which we need to start drawing line is decided depending upon orientation and co-ordinates

For example,
If direction is left then we will draw line from bottom left corner of the bounding box to predicted co-ordinates.

# Section 4: GUI Interface

## Section 4.1: Sign In Page

![GUI_1](https://user-images.githubusercontent.com/38041438/97117425-e9faed00-16c0-11eb-9acc-48f32066a4b0.jpg)

## Section 4.2: Initial Page

![](https://user-images.githubusercontent.com/38041438/96207373-eed0db80-0f1f-11eb-9b29-1237e3a08f87.jpg)

## Section 4.3: Camera Interface

![GUI_3](https://user-images.githubusercontent.com/38041438/97117407-d3ed2c80-16c0-11eb-9554-97b0326a89fc.jpg)


# References
1. https://github.com/Mayur619/point_tool
2. Goswami M., Prem Prakash V., Goswami D. (2019) Animal-Vehicle Collision Mitigation Using Deep Learning in Driver Assistance Systems. In: Singh M., Gupta P., Tyagi V., Flusser J., Ören T., Kashyap R. (eds) Advances in Computing and Data Sciences. ICACDS 2019. Communications in Computer and Information Science, vol 1045. Springer, Singapore. https://doi.org/10.1007/978-981-13-9939-8_26