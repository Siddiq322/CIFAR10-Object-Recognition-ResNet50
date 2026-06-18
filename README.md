# CIFAR10 Object Recognition using ResNet50

This project implements image classification on the CIFAR-10 dataset using a pre-trained ResNet50 deep learning model.

## Project Structure

```
CIFAR10-Object-Recognition-ResNet50/
│
├── notebooks/
│   ├── CIFAR10_Training.ipynb
│   └── Object_Prediction.ipynb
│
├── model/
│   └── cifar10_resnet50.keras
│
├── images/
│   ├── sample_prediction.png
│   ├── training_accuracy.png
│   └── training_loss.png
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Overview

This repository contains a ResNet50-based image classification model trained on the CIFAR-10 dataset. The project demonstrates:

- **Model Training**: Training ResNet50 on CIFAR-10 dataset
- **Object Prediction**: Making predictions on new images
- **Performance Metrics**: Visualization of training accuracy and loss

## Dataset

CIFAR-10 is a widely-used dataset consisting of 60,000 32x32 color images in 10 classes (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck).

## Requirements

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Notebooks

### CIFAR10_Training.ipynb
- Data loading and preprocessing
- Model architecture and training
- Performance evaluation
- Results visualization

### Object_Prediction.ipynb
- Loading the trained model
- Making predictions on sample images
- Visualizing predictions with confidence scores

## Model

The pre-trained ResNet50 model is saved as `cifar10_resnet50.keras` in the model directory.

## Usage

1. **For Training**:
   - Open `CIFAR10_Training.ipynb`
   - Run all cells to train the model

2. **For Predictions**:
   - Open `Object_Prediction.ipynb`
   - Provide image paths and run the prediction cells

## Results

The model achieves competitive accuracy on the CIFAR-10 test set with visualization of:
- Training accuracy curves
- Training loss curves
- Sample predictions

## Author

SIDDIQ322

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss proposed changes.
