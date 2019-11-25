## About
* SSD stands for Single Shot MultiBox Detector
* Paper was released in Nov 2016
* Reached new records in terms of performance and precision for object detection tasks
* Scoring over 74% mAP (mean Average Precision) at 59 frames per second on standard datasets such as [[PascalVOC]] and [[COCO]]

## Details
* Single Shot: Tasks of object localization and classification are done in a single forward pass of the network
* MultiBox: Technique for bounding box regression developed by Szegedy et al
* Detector: The network is an object detector that also classifies those detected objects

## Part of [[MLPerf Inference]]
* SSD-ResNet34
* SSD-MobileNet-v1

## See also 
* [[RESNET-50]]