<a id="readme-top"></a>

<div align="center">

<a href="https://github.com/syedtaj7/Sign-Language-using-Mediapipe"><img src="docs/readme/hero.svg" width="100%" alt="Sign Language Translator: Show a hand sign to your webcam, get the letter"></a>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">&nbsp;<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">&nbsp;<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">

Point your hand at the camera and the app crops it, normalizes it and predicts the letter, in real time.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### ✋ Hand tracking
cvzone (MediaPipe) finds your hand and crops a square around it.

</td>
<td width="50%" valign="top">

### 📸 Collect your own data
`DataCollection.py` saves cropped hand images per letter.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Classifier
A Keras model (e.g. exported from Teachable Machine) predicts the letter.

</td>
<td width="50%" valign="top">

### 🔤 Letters
Ships with labels for A, B and C. Add more by collecting data and retraining.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart LR
  W[Webcam]:::a --> H[Detect hand]:::b --> C[Crop to 300×300]:::a
  C --> K[Keras classifier]:::b --> L[Letter on screen]:::a
  classDef a fill:#f59e0b22,stroke:#f59e0b
  classDef b fill:#ec489922,stroke:#ec4899
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🔤 Sample signs

<p align="center">
<img src="A.png" width="28%" alt="Sign for A">&nbsp;<img src="B.png" width="28%" alt="Sign for B">&nbsp;<img src="C.png" width="28%" alt="Sign for C">
</p>

🎥 Demo video: [`Sign Language video.mp4`](Sign%20Language%20video.mp4)

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/Sign-Language-using-Mediapipe
cd Sign-Language-using-Mediapipe
pip install opencv-python cvzone mediapipe tensorflow numpy

python DataCollection.py   # press S to save images into Data/<letter>
# train a model (e.g. Teachable Machine), export Keras to Model/keras_model.h5 + Model/labels.txt
python main.py
```

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
A.png
B.png
C.png
DataCollection.py        # captures training images
main.py                  # live recognition
README.md
Sign Language video.mp4
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe">
<img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
</p>

</details>


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
