# smart-waste-segregation
Smart waste segregation using computer vision, MobileNetV2 and TensorFlow Lite
# Smart Waste Segregation

This project is about identifying different types of waste using a camera and a machine learning model.

For the current version, the model can classify:

* Metal
* Paper
* Plastic

I used **MobileNetV2** with transfer learning to train the model.

## What I did

1. Collected and prepared the waste images.
2. Created a 3-class dataset for metal, paper and plastic.
3. Trained the MobileNetV2 model.
4. Tested the model using sample images.
5. Converted the trained model to TensorFlow Lite.
6. Applied INT8 quantization.
7. Tested the model with images captured using a webcam.

## Results

The model got around **94% accuracy** on the validation data.

| Class   | Precision | Recall | F1-score |
| ------- | --------: | -----: | -------: |
| Metal   |      0.90 |   0.97 |     0.94 |
| Paper   |      0.95 |   0.93 |     0.94 |
| Plastic |      0.96 |   0.94 |     0.95 |

## Files

**`training.ipynb`**
Contains the model training and evaluation.

**`camweb_prediction.ipynb`**
Contains the webcam image capture and prediction code.

## Technologies

Python, TensorFlow, TensorFlow Lite, MobileNetV2, NumPy and PIL.

## Future Work

I am working on connecting the prediction system with an ESP32 and a servo motor so that the waste can be directed to the correct compartment.

**Project status: Work in progress.**
