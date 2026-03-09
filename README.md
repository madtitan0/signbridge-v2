<h1 align="center">
  <img src="images/girl.png" width="60" alt="SignBridge Logo" />
  <br/>
  SignBridge
</h1>

<p align="center">
  <strong>Bridging the communication gap between the hearing and deaf communities through AI-powered sign language recognition and interactive learning.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-2.3.3-black?logo=flask" />
  <img src="https://img.shields.io/badge/TensorFlow-2.13-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/Next.js-TensorFlow.js-black?logo=next.js" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
</p>

---

## 🌟 Overview

**SignBridge** is a full-stack sign language learning and real-time translation platform. It combines a custom-trained Convolutional Neural Network (CNN) for ASL alphabet recognition (via webcam) with a rich interactive web frontend for learning, quizzing, and exploring common phrases — all designed to make sign language accessible to everyone.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **Live Camera Translation** | Real-time ASL hand sign recognition via webcam using a custom-trained CNN model |
| 📚 **Interactive Sign Library** | Browse and learn all 26 ASL alphabets with clear visual references |
| 💬 **Phrase Library** | Explore common everyday phrases in sign language with images |
| 🃏 **Card Mode** | Flashcard-style learning for quick memorization |
| 🧠 **Quiz Mode** | Test your ASL knowledge with interactive multiple-choice quizzes |
| 🖥️ **TensorFlow.js Hand Detection** | Client-side real-time hand pose detection using MediaPipe/TF.js |
| 🔐 **Auth Pages** | Login and sign-up pages for future backend integration |

---

## 🏗️ Project Architecture

```
signbridge/
├── app.py                    # Flask backend — serves live video translation
├── train.py                  # CNN training script
├── sign_model.h5             # Trained Keras model (26 ASL letters + special tokens)
├── labels.json               # Class label mapping
├── requirements.txt          # Python dependencies
│
├── index.html                # Landing page
├── index2.html               # Sign alphabet library
├── cardmode.html             # Flashcard learning mode
├── phrases.html              # Common phrase library
├── quiz mode.html            # Interactive quiz mode
├── alpha.html                # Full alphabet reference
├── login.html                # Login page
├── signup.html               # Sign-up page
│
├── templates/
│   └── translate.html        # Flask template for live translation stream
│
├── dataset/                  # ASL training image dataset (A–Z, space, del, nothing)
├── images/                   # UI assets and background images
├── signs/                    # Individual letter sign images
├── phrase/                   # Common phrase images
├── videos/                   # Demo/tutorial videos
│
└── handsign-tensorflow/      # Next.js + TensorFlow.js hand detection module
    ├── pages/
    ├── components/
    ├── styles/
    └── package.json
```

---

## 🤖 ML Model — ASL CNN Classifier

The core sign recognition engine is a custom CNN trained on 29 classes (A–Z + `space`, `del`, `nothing`):

- **Input:** 64×64 RGB frames from webcam
- **Architecture:** 3× `Conv2D → MaxPool2D` → Flatten → Dense(256) → Dropout(0.5) → Softmax
- **Training:** ImageDataGenerator with augmentation (rotation, zoom, horizontal flip)
- **Output:** Predicted ASL letter + confidence score in real time

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.10 or higher  
- Node.js 18+ and Yarn (for the TensorFlow.js component)  
- A webcam (for live translation)

---

### 🐍 Flask Backend Setup

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/signbridge.git
cd signbridge

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the Flask server
python app.py
```

> The backend will start at **http://localhost:5000**. Open `index.html` in a browser to access the full app.

---

### ⚡ TensorFlow.js Component (Next.js)

```bash
cd handsign-tensorflow

# Install dependencies
yarn install

# Start the development server
yarn dev
```

> Runs at **http://localhost:3000** — the "Live Translate" button on the homepage links here.

---

### 🏋️ Re-train the Model (Optional)

If you want to retrain with your own dataset:

```bash
# Edit the dataset_dir path in train.py to point to your local dataset
python train.py
```

The script will save the new model as `sign_model.h5`.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Backend** | Python, Flask |
| **ML Model** | TensorFlow / Keras (CNN) |
| **Hand Detection** | TensorFlow.js, MediaPipe Handpose |
| **UI Framework (TF.js)** | Next.js, React, Chakra UI |
| **Computer Vision** | OpenCV |

---

## 📁 Dataset

The `dataset/` directory contains training images organized into class subfolders:

```
dataset/
├── A/   ├── B/   ├── C/   ...  ├── Z/
├── space/
├── del/
└── nothing/
```

> ⚠️ The dataset directory is excluded from this repository (`.gitignore`) due to size. You can collect your own images or use a public ASL dataset such as [Kaggle ASL Alphabet](https://www.kaggle.com/datasets/grassknoted/asl-alphabet).

---

## 🚧 Roadmap

- [ ] Firebase authentication integration
- [ ] Sentence-level sign prediction (word sequences)
- [ ] Mobile-responsive UI improvements  
- [ ] Multilingual phrase support
- [ ] Progress tracking & user profiles
- [ ] Expand to include BSL (British Sign Language)

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repo  
2. Create a feature branch: `git checkout -b feature/your-feature`  
3. Commit your changes: `git commit -m "feat: add your feature"`  
4. Push and open a PR

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  Made with ❤️ to empower communication for all.
</p>
