# cig-captcha-ocr
End-to-end OCR system for 6-character CAPTCHA recognition using ResNet18 and multi-head classification.
# OCR End-to-End: 6-Character CAPTCHA Recognition

## Overview

This project develops a deep learning OCR system for recognizing distorted 6-character CAPTCHA images.

## Model

* ResNet18 backbone (ImageNet pretrained)
* Six independent classification heads
* AdamW optimizer
* CosineAnnealingWarmRestarts scheduler

## Dataset

* 20,000 training images
* 5,000 test images
* 2 corrupted labels removed during preprocessing

## Results

* Validation Character Accuracy: 100%
* Validation Sequence Accuracy: 100%

## Files

* OCR_End_to_End.ipynb
* best_model.pt drive link:https://drive.google.com/file/d/1-7QfxVL0ZD3dLbiuTzP6BCcmNtA6RBjf/view?usp=sharing
* training_history.csv
* training_curves.png
* submission.csv
