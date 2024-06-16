OCR systems typically split their systems/models into: 
1. License plate localization, text/character detection (AND/OR character segmentation), character recognition (up to 3 models) 
2. License plate localization, detection & recognition (up to 2/3 models) 

Character/Text Detection (segmentation techniques can be applied after text detection): 
* Mask R-CNN (can be used for both detection and segmentation) 
* EAST (An Efficient and Accurate Scene Text Detector) 
* TextBoxes++ (Uses SSD - Single Shot Multibox Detector) 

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
* CRNN (end-to-end trainable, doesn't need character segmentation) 