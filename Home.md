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

Data Augmentation:
Brightness
Contrastx
Hue
Saturation
Noise
Scaling
Cropping
Flipping
Rotating
[Random Erase](https://arxiv.org/pdf/1708.04896.pdf)
[CutOut](https://arxiv.org/pdf/1708.04552.pdf)
[Hide-and-Seek](https://arxiv.org/pdf/1811.02545.pdf)
[GridMask](https://arxiv.org/pdf/2001.04086.pdf)
[MixUp](https://arxiv.org/pdf/1710.09412.pdf)
[CutMix](https://arxiv.org/pdf/1905.04899.pdf)
[Mosaic](https://arxiv.org/pdf/2004.10934.pdf)

[Hard Negative Eample Mining](https://arxiv.org/pdf/2007.12749.pdf)
[Online Hard Example Mining](https://openaccess.thecvf.com/content_cvpr_2016/papers/Shrivastava_Training_Region-Based_Object_CVPR_2016_paper.pdf)
[Focal Loss](https://arxiv.org/pdf/1708.02002.pdf)

**Data Augmentation**
Photometric Distortion -> Brightness, Contrast, Hue, Saturation, Noise of image.
Geometric Distortion   -> Scaling, Cropping, Flipping, Rotating.
Occlusion Augmentation -> Random Erase, CutOut,  Hide-and-seek, grid mask.
Multiple Images        -> MixUp, CutMix, GAN.


