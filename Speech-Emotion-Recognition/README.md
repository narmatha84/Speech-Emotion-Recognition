# Speech Emotion Recognition for Tamil-English Code-Mixed Speech

## Overview
This project focuses on Speech Emotion Recognition (SER) for Tamil-English code-mixed speech using Deep Learning.

The system classifies speech into:
- Angry
- Happy
- Sad

A CNN-based architecture was trained using Mel-Spectrogram features extracted from custom-recorded Tamil-English code-mixed audio samples.

---

## Features
- Custom Tamil-English code-mixed dataset
- Mel-Spectrogram feature extraction
- CNN-based emotion classification
- Audio augmentation techniques
- Confusion matrix visualization
- Training and evaluation pipeline

---

## Technologies Used
- Python
- PyTorch
- Librosa
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Dataset
The dataset was created manually using recordings from two speakers in a low-resource Tamil-English code-mixed setting.

Emotions included:
- Angry
- Happy
- Sad

---

## Model Architecture
The proposed CNN architecture contains:
- 3 Convolutional Layers
- ReLU Activation
- Max Pooling
- Dropout Regularization
- Fully Connected Layers

---

## Results
- Best Test Accuracy: **82.6%**
- Strong performance for Happy and Sad emotions
- Angry emotion showed partial confusion with Sad speech

---

## Sample Outputs

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### Training Curve
![Training Curve](images/training_curve.png)

---

## Future Improvements
- Add more speakers
- Add neutral emotion class
- Explore Transformer-based architectures
- Expand dataset size
- Improve cross-speaker generalization

---

## Author
Narmatha Shree P