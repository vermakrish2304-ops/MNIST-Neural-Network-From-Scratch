# 🧠 MNIST Handwritten Digit Classifier — Neural Network from Scratch

> A 3-layer feedforward neural network built entirely from scratch
> in Python using only NumPy — no TensorFlow, no PyTorch, no ML
> frameworks. Includes forward classification and reverse querying
> to visualize what the network has learned.

---

## 📌 Overview

This project implements a **feedforward neural network from
scratch** to classify handwritten digits from the MNIST dataset.
The network is trained using **backpropagation** with **sigmoid
activation**. 

Two notebooks are included:
- **sigmoid.ipynb** — core classifier: train, test, and evaluate
- **reverse.ipynb** — extended version with `back_query`: runs
  the network in reverse to generate digit images from learned
  weights

---

## 🧠 Network Architecture

| Parameter | Value |
|-----------|-------|
| Input Nodes | 784 (28×28 pixel image) |
| Hidden Nodes | 200 |
| Output Nodes | 10 (digits 0–9) |
| Activation Function | Sigmoid (`scipy.special.expit`) |
| Inverse Activation | Logit (`scipy.special.logit`) |
| Learning Rate | 0.1 |
| Epochs | 5 |
| Training Data | MNIST (100 samples) |
| Test Data | MNIST (10 samples) |

---

## ⚙️ How It Works

### Forward Pass (Classification)
1. Input image (784 pixels) normalized to range [0.01, 1.00]
2. Hidden layer — weighted sum → sigmoid activation
3. Output layer — weighted sum → sigmoid activation
4. Output node with highest value = predicted digit

### Backpropagation (Training)
- Output error: `target - output`
- Hidden error back-propagated through output weights
- Weights updated via gradient descent:
  - `W_ho += lr × (error × output × (1 - output)) × hiddenᵀ`
  - `W_ih += lr × (error × hidden × (1 - hidden)) × inputᵀ`

### Reverse Query (back_query)
- Takes a target label as input
- Runs the network **backwards** using inverse sigmoid (logit)
- Reconstructs what input image the network associates with
  that digit — visualizes the network's internal representation
- Output normalized to [0.01, 0.99] range before inverse
  activation at each layer

---

## 📁 Files

- `sigmoid.ipynb` — Core neural network: train, query, evaluate
- `reverse.ipynb` — Extended version with reverse query
- `README.md`

---

## 🛠️ Libraries Used

| Library | Purpose |
|---------|---------|
| NumPy | Matrix operations, weight updates |
| SciPy | Sigmoid & logit activation functions |
| Matplotlib | Digit image visualization |

---

## ▶️ How to Run

1. Clone the repository
2. Ensure CSV files are in the same directory as notebooks
3. Open either notebook in Jupyter
4. Run all cells sequentially
5. For `reverse.ipynb` — change `label = 0` to any digit
   (0–9) to visualize that digit's learned representation

---

## 🏫 Institution

**Birla Institute of Technology, Mesra**
Department of Electronics & Communication Engineering
Batch of 2028
