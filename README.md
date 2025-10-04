# 🧬 Evolution of Convolutional Neural Networks (CNNs)

This repository is a **comprehensive deep learning series** built with **PyTorch**, showcasing the **evolution of Convolutional Neural Networks** — starting from a simple **Multi-Layer Perceptron (MLP)** to advanced architectures like **LeNet**, **AlexNet**, **VGG**, and **ResNet**.

Each notebook demonstrates how architectures evolved over time, how design changes impacted performance, and how modern CNNs solved challenges faced by earlier models.

---

## 📘 Project Overview

This project is designed for learners and practitioners who want to:
- Understand how **CNN architectures evolved** over time.
- Implement each architecture **from scratch using PyTorch**.
- Compare performance, design choices, and training behavior.
- Build a strong foundation for **modern computer vision models**.

---

## 🗂️ Repository Structure

```bash
├── data/ # MNIST / CIFAR datasets
├── notebooks/
│ ├── 1_mlp.ipynb # Multi-Layer Perceptron (Baseline)
│ ├── 2_lenet.ipynb # LeNet-5 Architecture
│ ├── 3_alexnet.ipynb # AlexNet Architecture
│ ├── 4_vgg.ipynb # VGG16 / VGG19 Architecture
│ └── 5_resnet.ipynb # ResNet Architecture
├── models/ # Saved model weights
├── pyproject.toml # Dependencies list
└── README.md # Project documentation

```


---
```bash
## 🧩 Architectures Covered

| Model | Year | Key Innovation | Description |
|--------|------|----------------|--------------|
| **MLP** | 1980s | Fully connected layers | Simple neural network, baseline for comparison |
| **LeNet-5** | 1998 | Convolution + Pooling | First successful CNN, used for digit recognition |
| **AlexNet** | 2012 | ReLU + GPU + Dropout | Revived deep learning, huge ImageNet success |
| **VGG** | 2014 | 3×3 Convs + Depth | Showed deeper networks improve accuracy |
| **ResNet** | 2015 | Skip Connections | Solved vanishing gradient, enabled ultra-deep CNNs |

---
```
## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/evolution-of-cnn.git
cd evolution-of-cnn
```

2️⃣ Create a Virtual Environment (Optional)
```bash
python -m venv .venv
source .venv/bin/activate   # (Linux/Mac)
.venv\Scripts\activate      # (Windows)
```

3️⃣ Install Dependencies
```bash
pip install -e .
```

4️⃣ Launch Jupyter Notebook
```bash
jupyter notebook
```

Open any notebook from the notebooks/ folder to start exploring the models.
---

📊 Datasets Used

MNIST → for MLP and LeNet

CIFAR-10 / ImageNet subset → for AlexNet, VGG, ResNet

Automatic download via torchvision.datasets

--- 
🚀 Results Summary
Model	Dataset	Test Accuracy	Notes
MLP	MNIST	~98%	Baseline model

---
🧑‍💻 Author

Mahavir Rajpurohit
📍 Mumbai, India
💼 Machine Learning Engineer | Deep Learning & Quant Research Enthusiast

🔗 [LinkedIn](www.linkedin.com/in/mahavir-rajpurohit-34b79b19a) | [GitHub](https://github.com/mrajpurohit1912)