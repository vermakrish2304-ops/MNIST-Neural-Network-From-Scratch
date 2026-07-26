# 🧠 MNIST Handwritten Digit Classifier — Neural Network from Scratch

> A 3-layer feedforward neural network built entirely from scratch
> in Python using only NumPy — no TensorFlow, no PyTorch, no
> ML frameworks. Trained and tested on the MNIST dataset.

---

## 📌 Overview

This project implements a **feedforward neural network from
scratch** to classify handwritten digits from the MNIST dataset.
The network is trained using **backpropagation** and uses the
**sigmoid activation function** throughout. No high-level ML
libraries were used — the forward pass, loss computation, and
weight updates are all implemented manually.

---

## 🧠 Network Architecture

| Parameter | Value |
|-----------|-------|
| Input Nodes | 784 (28×28 pixel image) |
| Hidden Nodes | 200 |
| Output Nodes | 10 (digits 0–9) |
| Activation Function | Sigmoid |
| Learning Rate | 0.1 |
| Epochs | 5 |
| Training Data | MNIST (100 samples) |
| Test Data | MNIST (10 samples) |

---

## ⚙️ How It Works

**Forward Pass:**
1. Input image (784 pixels) normalized to range [0.01, 1.00]
2. Hidden layer computes weighted sum → sigmoid activation
3. Output layer computes weighted sum → sigmoid activation
4. Output node with highest value = predicted digit

**Backpropagation:**
- Output error computed as `target - output`
- Hidden layer error back-propagated through output weights
- Weights updated using gradient descent:
  - `W_ho += lr × (error × output × (1 - output)) × hiddenᵀ`
  - `W_ih += lr × (error × hidden × (1 - hidden)) × inputᵀ`

**Weight Initialization:**
- Weights sampled from normal distribution
- Std deviation = `1/√(number of input nodes)` per layer

---

## 📊 Results

Network tested on MNIST test samples — predicted digit matched
correct label evaluated via scorecard array. Performance metric
computed as:

```
performance = correct predictions / total predictions
```

---

## 📁 Files

- `sigmoid.ipynb` — Jupyter notebook with full implementation
- `README.md`

---

## 🛠️ Libraries Used

| Library | Purpose |
|---------|---------|
| NumPy | Matrix operations, weight updates |
| SciPy | Sigmoid activation (`scipy.special.expit`) |
| Matplotlib | Visualizing handwritten digit images |

---

## ▶️ How to Run

1. Clone the repository
2. Ensure `mnist_train_100.csv` and `mnist_test_10.csv`
   are in the same directory
3. Open `sigmoid.ipynb` in Jupyter Notebook
4. Run all cells sequentially

---

## 🏫 Institution

**Birla Institute of Technology, Mesra**
Department of Electronics & Communication Engineering
Batch of 2028
