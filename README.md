# 🧍‍♂️ Human Fall Detection using AlphaPose + BiLSTM + SAM

## 📌 Project Overview

This project presents a **robust human fall detection system** that combines **pose estimation, temporal modeling, and segmentation** to accurately identify fall events.

Unlike traditional vision-based methods, this system uses **human skeletal keypoints** and **temporal deep learning models** to reduce false positives and improve reliability.

---

## 🎯 Problem Statement

Detecting human falls is critical in:

* Elderly care systems
* Surveillance applications
* Smart healthcare monitoring

Traditional approaches struggle with:

* False alarms (sitting, bending)
* Background noise
* Lighting variations

---

## 🧠 Proposed System Architecture

### 🔹 1. Human Pose Estimation (AlphaPose)

* Extracts **body keypoints (skeleton joints)** from each frame
* Converts raw video into structured pose data
* Robust to background and lighting changes

---

### 🔹 2. Temporal Modeling using BiLSTM

* Uses **Bidirectional LSTM** to capture motion patterns
* Processes sequences of keypoints over time

👉 **Why BiLSTM over LSTM?**

* LSTM → uses only past information
* BiLSTM → uses **past + future context**
* Leads to:

  * Better sequence understanding
  * Reduced false positives
  * Improved accuracy

---

### 🔹 3. Human Segmentation using SAM + BiLSTM

* Uses **Segment Anything Model (SAM)** for precise human region extraction
* Removes background noise
* Enhances feature quality before temporal modeling

---

### 🔹 4. Ensemble Learning (Proposed Enhancement)

* Combines predictions from multiple models
* Improves robustness and generalization
* Reduces classification errors

---

## ⚙️ Workflow

1. Input video stream
2. Extract frames
3. Detect human keypoints using AlphaPose
4. Apply segmentation (SAM)
5. Create temporal sequences
6. Feed sequences into BiLSTM
7. Classify:

   * Fall
   * Non-Fall

---

## 🧪 Dataset & Features

* Keypoint coordinates (x, y)
* Temporal sequences of frames
* Derived motion features

---

## 📊 Results & Observations

* BiLSTM improves temporal understanding compared to LSTM
* Reduced false positives (e.g., sitting vs falling)
* More stable predictions across sequences

---

## 🔑 Key Advantages

* Pose-based approach (not dependent on raw pixels)
* Robust to lighting and background changes
* Efficient compared to full video-based models

---

## ⚠️ Limitations

* Depends on pose estimation accuracy
* Struggles with occlusions
* Requires continuous frame sequences

---

## 🔮 Future Scope

* Real-time deployment with edge devices
* Multi-person fall detection
* Integration with alert/notification systems
* Transformer-based temporal models

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* AlphaPose
* Segment Anything Model (SAM)

---

## 📂 Project Structure

```bash
HumanPose-Fall-Detection/
│── data/
│── models/
│── notebooks/
│── scripts/
│── outputs/
│── README.md
│── requirements.txt
```

---

## 🚀 How to Run

```bash
git clone https://github.com/yourusername/HumanPose-Fall-Detection.git
cd HumanPose-Fall-Detection
pip install -r requirements.txt
```



## 👤 Author

Girish Munigeti
