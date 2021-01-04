Welcome to the YOLOv4 wiki!

A Backbone network is pre-trained on ImageNet.  
(GPU) -> VGG, ResNet, ResNeXt, DenseNet
(CPU) -> SqueezeNet, MobileNet, ShuffleNet

A head network is used to predict classes and bounding boxes of objects.
(Two stage) -> R-CNN, fast R-CNN, faster R-CNN, R-FCN, Libra R-CNN. 
            -> (Anchor Free) -> RepPoints
(One stage) -> YOLO, SSD, RetinaNet
            -> (Anchor Free) -> CenterNet, CornerNet, FCOS

A neck network is composed of several bottom-up paths and several top-down paths.
            -> Feature Pyramid Network (FPN)
            -> Path Aggregation Network (PAN)
            -> BiFPN
            -> NAS-FPN

**Data Augmentation**
Photometric Distortion -> Brightness, Contrast, Hue, Saturation, Noise of image.
Geometric Distortion   -> Scaling, Cropping, Flipping, Rotating.
Occlusion Augmentation -> Random Erase, CutOut,  Hide-and-seek, grid mask.
Multiple Images        -> MixUp, CutMix, GAN.


