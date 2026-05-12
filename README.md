# 🗑️ Garbage Classification AI

An image classification model that identifies types of garbage 
using deep learning (MobileNetV2 fine-tuned with TensorFlow/Keras).

## 📊 Classes
<!-- List your class names from class_names.json -->
e.g. cardboard, glass, metal, paper, plastic, trash

## 🚀 Live Demo
Try it here: [Garbage Classifier Demo](https://huggingface.co/spaces/KyawSu/garbage-classifier-demo)

## 🧠 Model
- Base model: MobileNetV2 (transfer learning)
- Fine-tuned with custom garbage dataset
- Exported to TFLite for deployment

## 📁 Project Structure
ImageClassification/
├── model/
│   ├── class_names.json
│   └── garbage_classifier.tflite
└── notebook/
    └── garbage_classifier.ipynb

## 🛠️ How to Run Locally
pip install tensorflow gradio pillow numpy
python app.py

## 📦 Dataset
<!-- Add where you got your dataset, e.g. Kaggle -->
