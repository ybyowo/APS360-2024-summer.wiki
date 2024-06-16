ALPR (with OCR) systems typically split their systems/models into: 
1. License plate localization, text/character detection (AND/OR character segmentation), character recognition (up to 3 models) 
2. License plate localization, detection & recognition (up to 2/3 models) 

Character/Text Detection (segmentation techniques can be applied after text detection): 
* [Mask R-CNN](https://arxiv.org/pdf/1703.06870) (can be used for both detection and segmentation) 
* [EAST](https://arxiv.org/abs/1704.03155) (An Efficient and Accurate Scene Text Detector) 
* TextBoxes++ (Uses SSD - Single Shot Multibox Detector) ([Textboxes](https://arxiv.org/abs/1611.06779))([textboxes++](https://arxiv.org/abs/1801.02765))
* CTPN (Connectionist Text Proposal Network)
* [SegLink](https://arxiv.org/abs/1703.06520) (FCN)

Notes: [Comparison of YOLO, SSD, EAST for text detection](https://www.charactell.com/resources/a-comparison-of-deep-learning-models-for-text-detection/), this article claims that YOLOv3 did best for text detection in natural images 

Detection + Recognition Combined: 
* CRNN (Convolutional Recurrent Neural Network) 

Segmentation Techniques: ([Paper Analyzing Character Segmentation Strategies](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=506792))
* Thresholding 
* Dissection Techniques (Projection, Bounding Box Analysis, Connected Component Analysis) 
* Contour Detection 

Notes: 
* Character segmentation/recognition model doesn't need to be the best performance on the market 
* since ALPR is a rather simple task in terms of text recognition (text is all printed, not handwritten) 

Character/Text Recognition (should be able to handle text with distortions/irregular layout): ([Open source OCR system and their potential models used](https://mmocr.readthedocs.io/en/latest/textrecog_models.html))
* ASTER (An Attentional Scene Text Recognizer with Flexible Rectification)
![image](https://github.com/ybyowo/APS360-2024-summer/assets/92766077/822430d4-0a8f-4bbb-817b-2d8e604b41ff)
* CRNN (end-to-end trainable, doesn't need character segmentation) 
![image](https://github.com/ybyowo/APS360-2024-summer/assets/92766077/5893815b-e2b2-450c-bbe1-e0c9f891cdb6)


Conclusion Notes: 
1. Character detection/segmentation 
* Other than YOLO, it seems like Mask-RCNN and EAST may be most preferable (both are open-source (to my knowledge) and implemented on python)

Resources to look into: 
* [https://arxiv.org/pdf/1507.05717](https://arxiv.org/pdf/1507.05717)
* [https://github.com/qubvel/segmentation_models?tab=readme-ov-file#models-and-backbones](https://github.com/qubvel/segmentation_models?tab=readme-ov-file#models-and-backbones)
* [repo that looks into text detection and lists a lot of resources](https://github.com/mvoelk/ssd_detectors)
* [project using SSD and DPM](https://arxiv.org/pdf/1912.02441)
* [SSD](https://arxiv.org/abs/1512.02325)