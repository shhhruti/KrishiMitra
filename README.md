# KrishiMitra – Plant Disease Detection System

KrishiMitra is a machine learning-based application that identifies plant diseases from leaf images using deep learning models. It is designed to support early detection and improve agricultural decision-making.

---

## Overview

The application takes an image of a plant leaf as input and predicts the disease category using trained convolutional neural networks. The system is built to be simple, efficient, and easy to use.

---

## Features

* Plant disease detection from leaf images
* Multiple deep learning models for prediction
* Simple and user-friendly interface
* Modular and extensible codebase

---

## Tech Stack

* Python
* TensorFlow / Keras
* CNN architectures: MobileNetV2, DenseNet121, EfficientNetB0

---

## Project Structure

KrishiMitra/
│── basic_ui_app.py
│── plant_disease_app.py
│── requirements.txt
│── *.h5 (trained models)

---

## Setup

1. Clone the repository:
   git clone https://github.com/shhhruti/KrishiMitra.git
   cd KrishiMitra

2. (Recommended) Create a virtual environment:
   python -m venv venv
   venv\Scripts\activate

3. Install dependencies:
   pip install -r requirements.txt

---

## Run

python plant_disease_app.py

or

python basic_ui_app.py

---

## Notes

* Python 3.10 is recommended for compatibility with TensorFlow
* Model files (.h5) are large and may affect repository size

---

## Future Improvements

* Web-based deployment
* Mobile integration
* Expanded dataset support

---

## Author

Shruti Paulastye
