Welcome to the avc-detection wiki!
1. **Title**: Deep Learning Driven Visual Path Prediction From a Single Image

   **Authors**: Siyu Huang ; Xi Li  ; Zhongfei Zhang ; Zhouzhou He ; Fei Wu ; Wei Liu ; Jinhui Tang ; Yueting Zhuang

   **Link**: https://arxiv.org/pdf/1601.07265.pdf

   **Synopsis**: Siyu Huang et al. [1] created a Reward map with spatial matching network from the image and an object. Reward maps identify reachable areas from the given image. Furthermore, they estimated the orientation of the object. Unified path planning schemes used reward map along with orientation to predict possible paths from the identified object. 

   **Use in the project**: 
Once the animal is recognized in the image, we can find out the reachable area for that animal. For example, for the animal that is roaming on the road, reachable areas could be defined as sides of the road but if there is a fence across the road, the reachable area would be limited to that area. We could use reward maps to accomplish the task.
	Furthermore, we can use orientation estimation networks to estimate the direction in which the animal is headed. Merging these two models side-by side, we could find all possible paths where animals might head towards. Moreover, if the line of sight of the camera and any of the paths intersect, we could report that intersection as a collision.


2. **Title**: Animal-Vehicle Collision Mitigation Using Deep Learning in Driver Assistance Systems

   **Authors**: Mudit Goswami, V. Prem Prakash, and Dhruv Goswami  

   **Link**:  [https://link.springer.com/chapter/10.1007%2F978-981-13-9939-8_26](https://link.springer.com/chapter/10.1007%2F978-981-13-9939-8_26)  

   **Synopsis**:  
In this study, the author made a comparative study of three different object detection frameworks. **1**. R-CNN detection 2. YOLOv3 detection **3**. MobileNet-SSD detection. Among these frameworks, the MobileNet-SSD Object detection framework is the best suited for Real-Time Animal-Vehicle Collision Mitigation. The single-stage architecture of the SSD Network facilitates detection in the least time and generally gives good results, whereas the other two frameworks are seen to fail in performing effective real-time object detection on the CPU.  

   **Usage**:  
In MobileNet-SSD Object Detection Framework, the SSD and MobileNet are combined to provide better real-time object detection. The MobileNet-SSD framework used is trained on a small dataset. It detects a small class of labeled objects including animals, however, it provides detection to unlabelled objects also, using the labeled objects.

3. **Title**: Automatic individual pig detection and tracking in surveillance videos

   **Authors**: Lei Zhang, Helen Gray, Xujiong Ye, Lisa Collins, Nigel Allinson

   **Link**:  https://arxiv.org/ftp/arxiv/papers/1812/1812.04901.pdf

   **Synopsis**:
The Authors propose a robust on-line multiple pig detection and tracking method which does not require manual marking or physical identification of the pigs, and works under both daylight and infrared (nighttime) light conditions. The paper discusses an automatic multiple object detection and tracking method to monitor individual pigs in a challenging environment. They detect individual pigs in complex environments such as light fluctuations and occlusion by insects. The model consists of 3 parts object detection, multiple object tracking and data association. Three methods viz. R-CNN, R-FCN and SSD were compared and SSD produces the best detection bounding boxes with high probability scores. Further, they compare the above mentioned methods and conclude that SSD has a relatively better detection performance with high probability as compared to others.
Usage :
Individual animal detection and tracking is a very important requirement in many video-based monitoring applications. I am planning to use Single Shot Detection (SSD) methods to identify individual animals on roads. So, it will be easy to identify how many animals are present on the road and take actions accordingly. We can also use SSD to recognize specific types of animals.
 
4. **Title**: Automated tracking to measure behavioural changes in pigs for health and welfare monitoring

   **Authors**: Stephen G. Matthews, Amy L. Miller,  Thomas PlÖtz  Ilias Kyriazakis 

   **Link**:  https://www.nature.com/articles/s41598-017-17451-6

   **Synopsis**:
The authors propose an automated monitoring system is developed; it automatically tracks pig movement with depth video cameras, and automatically measures standing, feeding, drinking, and locomotor activities from 3D trajectories. Predictions of standing, feeding, and drinking were validated, but not locomotor activities. Further, the behavior of pigs was observed using Area Under Curve(AUC) analysis and behaviors were classified as standing, feeding and NNV(Non-nutritive visits). Multi-animal tracking was performed by image processing on each depth frame (post-acquisition) from each camera to produce a series of time-stamped XYZ location points of all animals for behaviour measurement.
Usage:
Since animals express their internal state through behavior, changes in said behavior may be used to detect early signs of problems, such as in animal health. The behavior monitoring can be used to determine whether the animal is standing or sitting on the road.
 
