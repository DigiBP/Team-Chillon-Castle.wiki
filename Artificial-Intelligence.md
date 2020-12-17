# AI Service for Prescription

A range of handwritten recognition algorithms have been tried out ranging from the conventional Optical Character Recognition (OCR) algorithms to the most recent ones using deep learning. Since massive data sets comprising of a wide variety of font styles are required to train for an efficient handwritten recognition, printed prescriptions on a white background (to avoid noisy backgrounds) in a pre-defined format have been provided as inputs, with room to improve for various kinds of handwritten prescriptions in the future.

Pytesseract - wrapper for google tesseract OCR and it's functionalities have been imported via command line and implemented onto Google Colab so that there is no necessity to use a local machine. The system processes the prescription and recognizes the
the handwritten/printed characters on the prescription and the outputs it into our [patient database](https://docs.google.com/spreadsheets/d/1tbLYRSAfDMbr8cueQInhWVA6ISAD2c8kc9X7EonvOX8/edit?usp=sharing), where the rest of the process begins. 

The system pre-processes (skewing and binarization) the images and eliminates the background noise. The individual characters are segmented and features from each character are extracted in the convolutional layers, where a kernel is passed over an image. Multiple kernels learn all the features in the layers and in the end classification is thus modeled as an optimization problem, which updates the parameters (weights) till a satisfactory score is achieved. 

The code can be found [here.](https://github.com/DigiBP/Team-Chillon-Castle/blob/master/Project%20Artifacts/prescription_parser_v1.ipynb)

An example of a prescription might look like this: 

![prescription_melissa](https://user-images.githubusercontent.com/67758661/102200047-a3f22680-3ec4-11eb-8f01-a38ca261d329.jpeg)




