# Section 1: Goal Statement
# Section 2: Development requirements
# Section 3: Algorithms
## Section 3.1 Overview:
The algorithm that we are proposing for collision detection follows a two-phase approach. First being animal recognition with object detection framework which is followed by second component which is path projection. The image is either fetched by camera or any external source (from filesystem). Following image illustrates overview of all the main components of proposed system.
![Overview](https://user-images.githubusercontent.com/25664250/96076428-2b3e0200-0e62-11eb-91f2-1edcf1004e8c.jpeg)

## Section 3.2 Object detection framework

## Section 3.3 Intermediate image generation
As per the [x-coordinate, y-coordinate, height, width] estimated by object detection framework, bounding box will be drawn on the image with the help of OpenCV. Furthermore, on the top of bounding box, we will have a label predicting species of animal. Furthermore, these bounding box coordinates will be used by path projection algorithm to estimate orientation and reward map for the object.
# Section 4: Reporting results