# Handwritten Digit and Text Recognizer

A deep learning-based application that recognizes handwritten digits and characters using Convolutional Neural Networks (CNN). Built using TensorFlow and Keras, this system can process user input in real time through a drawing canvas or image upload.

---

## Introduction

Handwritten recognition is an important application of machine learning and computer vision. This project classifies handwritten digits (0–9) and alphabets (A–Z) using trained CNN models. The system preprocesses input images and predicts the corresponding character with high accuracy.

---

## Features

- Recognizes handwritten digits (0–9)  
- Recognizes handwritten alphabets (A–Z)  
- Real-time prediction using trained CNN models  
- Drawing canvas for user input  
- Image upload for predictions  
- High accuracy and efficient processing  
- Separate models for digits and text  

---

## Tech Stack

- Python  
- TensorFlow  
- Keras  
- NumPy  
- OpenCV  
- Matplotlib  

---

## Project Structure

Handwritten-Recognizer/
│
├── models/
│   ├── digit_model.h5
│   └── letter_model.h5
│
├── dataset/
│   ├── mnist/
│   └── emnist/
│
├── src/
│   ├── train_digit_model.py
│   ├── train_text_model.py
│   ├── predict.py
│   └── preprocess.py
│
├── app/
│   └── canvas_app.py
│
├── requirements.txt
└── README.md

---

## Installation

1. Clone the repository  
git clone https://github.com/your-username/handwritten-recognizer.git  
cd handwritten-recognizer  

2. Install dependencies  
pip install -r requirements.txt  

---

## Usage

Run prediction:
python src/predict.py  

Run drawing canvas:
python app/canvas_app.py  

Train models (optional):
python src/train_digit_model.py  
python src/train_text_model.py  

---

## Model Details

Digit Model:
- Dataset: MNIST  
- Classes: 10 (0–9)  
- Input: 28x28 grayscale images  

Text Model:
- Dataset: EMNIST  
- Classes: 26 (A–Z)  
- Input: 28x28 grayscale images  

Architecture:
- Convolutional layers  
- ReLU activation  
- MaxPooling layers  
- Fully connected layers  
- Softmax output  

---

## Results

- High accuracy on both digit and text recognition  
- Fast real-time predictions  
- Reliable performance on clean handwritten inputs  

---

## Applications

- Bank cheque processing  
- Form digitization  
- OCR preprocessing  
- Educational tools  
- Handwriting recognition systems  

---

## Future Improvements

- Improve accuracy with advanced models  
- Support cursive handwriting  
- Deploy as a web application  
- Mobile app integration  
- Multi-language recognition  

---

## Author

Harshitth R  
B.Tech CSE (AI & ML)  
Aspiring Software Developer and AI Engineer  
