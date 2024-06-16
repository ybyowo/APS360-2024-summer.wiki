OCR systems typically split their systems/models into: 
1. License plate localization, text/character detection + character segmentation, character recognition (up to 3 models) 
2. License plate localization, detection & recognition (up to 2 models) 

Character/Text Detection: 
* fdf

Detection + Recognition Combined: 
* CRNN (Convolutional Recurrent Neural Network) 

Notes: 
* Character segmentation/recognition model doesn't need to be the best performance on the market 
* since ALPR is a rather simple task in terms of text recognition (text is all printed, not handwritten) 