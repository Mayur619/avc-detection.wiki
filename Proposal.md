# Animal-Vehicle collision detection with path projection

# Section 1: Goal Statement

We propose to build an Android Application using computer vision and deep learning algorithms to predict animal-vehicle collision. 

The App will use the mobile phones camera to capture the image of an animal on the sidewalk or anyplace with an approaching vehicle and will show the probability of animal-vehicle collision. The main objective of the model will be to first recognize the animal in the image and try to project the path where it is headed. If their path collides with the path of vehicle, there is a collision. In that case, path projections and collision can be highlighted to warn the driver to slow down and avoid collision.

We will be considering a select class of animals for training the model. We will use object detection algorithms such as SSD or YOLO to first identify the animal in the image and then use the path projection algorithm to project the path of animal.

## Section 1.1 INPUT
Input to the System will be an image taken from the app using the phone camera(could be mounted on the vehicle dashboard). We consider the well lit photos and the image should not be blurry.

Input-
![deer_on_road](https://user-images.githubusercontent.com/38041438/97117254-a3f15980-16bf-11eb-9ddb-257b21ec9135.jpg)

## Section 1.2 Output
A typical output would be the a bounding box around the animal, animal name, its projected path, and the probability of collision with the vehicle. 

Output-
![output](https://user-images.githubusercontent.com/38041438/97117262-c08d9180-16bf-11eb-994b-3293736ef6e6.jpg)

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

# Section 3: Algorithms
## Section 3.1: Overview
The algorithm that we are proposing for collision detection follows a two-phase approach. First being animal recognition with object detection framework which is followed by second component which is path projection. The image is either fetched by camera or any external source (from filesystem). Following image illustrates overview of all the main components of proposed system. We plan to resize input image to the resolution of 512 X 512 since it is a native resolution accepted by YOLO V3
![Overview](https://user-images.githubusercontent.com/25664250/96076428-2b3e0200-0e62-11eb-91f2-1edcf1004e8c.jpeg)

## Section 3.2: Object detection framework
#### **YOLO**:
YOLO defines the object detection problem as a regression problem and proposes to spatially separate the bounding boxes and the associated class probabilities. Using a single convolutional neural network, YOLO predicts the class and class probabilities directly from full images in one evaluation. YOLO base network runs at 45 fps with no batch processing on a GPU, hence rendering it more suitable for real-time applications using CNNs. YOLO outperforms the Fast R-CNN; it makes less than half the number of background errors. YOLO is quite applicable to new and unexpected inputs due to its highly generalizable representation of the object. However, the tradeoff in YOLO is that of speed versus accuracy: good speed is achieved by lowering the accuracy levels.

We are going to use the YOLO object detection technique in our project. It will able to detect medium and large size objects in the frame. Below image is the output of the YOLO technique.

![yolo_](https://user-images.githubusercontent.com/26719418/96288497-617d9d80-0f98-11eb-9aa5-a3f33361f3cf.png)



## Section 3.3: Intermediate image generation
As per the [x-coordinate, y-coordinate, height, width] estimated by object detection framework, bounding box will be drawn on the image with the help of OpenCV. Furthermore, on the top of bounding box, we will have a label predicting species of animal. Furthermore, these bounding box coordinates will be used by path projection algorithm to estimate orientation and reward map for the object.

## Section 3.4:Path projection
Path projection algorithm takes the immediate image and passes it on to Spatial Matching Network(SMN) and Estimation Orientation Network(EON). SMN predicts  reward map which essentially signifies and indicates reachable areas for the object of interest and EON estimates the orientation of the object to predict all path in that direction. The backbone model used by both of these networks will be [AlexNet](https://en.wikipedia.org/wiki/AlexNet).  Following image indicates the expected output for path projection.


Reference: [Deep Learning Driven Visual Path Prediction from a Single Image](https://arxiv.org/pdf/1601.07265.pdf)

![](https://user-images.githubusercontent.com/25664250/96183663-0d1ce400-0eec-11eb-89b8-d88770c7e6bf.jpg)


We plan to leverage and modify following two datasets by manually augmenting necessary paths to it.

1. [Kit-ipf-Software and Datasets](http://www.ipf.kit.edu/english/code.php) 
2. [Trajectory forecasting benchmark dataset](http://trajnet.stanford.edu/)


We might expect reduced performance in terms of accuracy as these datasets belong to pedestrian path projection whereas we are trying to adapt them for animal trajectory projection. Only the most probable n paths for the animal will be projected on the image because if we project more paths, it might be unclear as there might be multiple overlapping and intersecting paths. For that matter, we are still considering the transformer neural network for trajectory projection in case where the dataset can not be modified to be used by SMN and EON.



## Section 3.5: Visualization
In this phase, we are essentially combining the output of Object detection and Path projection to visualize it on the top of input image. Bounding box coordinates from object detection are normalized and need to be scaled relative to the height and width of the image. Scaled co-ordinates are plotted on the image with [OpenCV Toolkit](https://docs.opencv.org/2.4/doc/tutorials/introduction/android_binary_package/android_dev_intro.html). ImageProc class of the OpenCV toolkit is really helpful here in performing some of the essential image transformation operations such as resizing with resize() and drawing bounding boxes with boundingRect(). This is accomplished with the help of the Canvas object which renders OverlayView. Furthermore, path projection will be indicated with either a set of points with fitLine() or a curve moving from the object of interest towards the targeted point in the image with polylines() method. 

# Section 4: GUI Interface

## Section 4.1: Sign In Page

![](https://user-images.githubusercontent.com/38041438/96****207134-50dd1100-0f1f-11eb-9d70-160259116eac.jpg)

## Section 4.2: Initial Page

![](https://user-images.githubusercontent.com/38041438/96207373-eed0db80-0f1f-11eb-9b29-1237e3a08f87.jpg)

## Section 4.3: Camera Interface

![](https://user-images.githubusercontent.com/38041438/96207412-0ad47d00-0f20-11eb-9b09-27e7f7907f8e.jpg)
