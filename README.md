# 😷 Face Mask Detection using TensorFlow

## 📌 Project Overview
This project detects whether a person is wearing a face mask or not using TensorFlow Object Detection API.

A custom image dataset was created and labeled to train the model for identifying:

- Mask 😷
- No Mask ❌

The trained model can detect face mask usage in real-time images.

---

## 🎯 Objective
To build a deep learning model capable of:

✔ Detecting faces  
✔ Classifying mask usage  
✔ Supporting real-time monitoring  

This system can be useful in:

- Public safety monitoring  
- Workplace compliance  
- Healthcare environments  

---

## 🧠 Model Used
The project uses:

➡️ Faster R-CNN v2 for object detection.

The model was trained on a custom dataset for approximately **4 hours**, achieving a final loss of:

⭐ 0.053

Training was performed using:

- TensorFlow GPU  
- NVIDIA 920MX (2GB)

---

## ⚙️ Installation

1. Install Anaconda (Python 3.8 recommended)
2. Install TensorFlow
3. Download TensorFlow Object Detection API:
   https://github.com/tensorflow/models
4. Download and extract this project.
5. Place the project files inside:

models/research/object_detection/

6. Open:

face_mask_detection.ipynb

7. Run detection on test images.

---

## 🖼️ Sample Results

<img src="result1.jpg">
<img src="result2.jpg">
<img src="result.jpg">
<img src="result3.jpg">
<img src="result4.jpg">
<img src="result5.jpg">

---

## 🚀 Outcome
The trained model successfully detects:

✔ Masked faces  
✔ Unmasked faces  

using deep learning object detection techniques.

---

## 🛠️ Tech Stack

- Python  
- TensorFlow  
- OpenCV  
- Faster R-CNN  
- CUDA (GPU support)