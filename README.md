# 🧠 Deep Learning Labs

**Author:** Abdulrahman Alamodi  
**Institution:** Albukhary International University (AIU)  

This repository contains my weekly lab notebooks for the **Deep Learning** course. It documents my practical progression from understanding foundational mathematical concepts to building and training complex, multi-layered neural network architectures.

---

## 📘 Repository Overview

Deep Learning is a powerful subfield of machine learning inspired by the structure and function of the human brain. This repository serves as a practical portfolio of my coursework, demonstrating the step-by-step construction of neural networks. 

The labs focus on the core mechanics of artificial intelligence, starting from individual neurons and activation functions, scaling up to simple networks, and ultimately exploring deep architectures with regularization techniques.

---

## 📂 Repository Architecture

```text
Deep-Learning_LABS/
├── 📓 DNN.ipynb
├── 📓 NN.ipynb
├── 📓 sigmoid_function.ipynb
└── 📄 README.md

```

---

## 🧩 Detailed Lab Breakdown

### 🔬 1. The Sigmoid Activation Function

* **File:** `sigmoid_function.ipynb`
* **Focus:** Mathematical Foundations & Non-linearity
* **Description:** Explores the mathematical underpinnings of artificial neurons by building the Sigmoid activation function from scratch using NumPy.
* **Implementation Details:** Calculates  for specific discrete inputs (from -10 to 10) to observe how it maps values to probabilities between 0 and 1. Concludes with visualizing the smooth S-curve alongside the computed discrete points using Matplotlib .

### 🧠 2. Foundational Neural Networks (NN)

* **File:** `NN.ipynb`
* **Focus:** Shallow Neural Networks & Image Classification
* **Description:** Implements a foundational Artificial Neural Network (ANN) using Keras to classify handwritten digits from the **MNIST dataset** .
* **Architecture & Training:** * **Preprocessing:** Flattened 28x28 images to 784-dimensional vectors, scaled pixel values (0-1), and applied one-hot encoding to the labels.
* **Model:** Sequential architecture with a single hidden layer (64 neurons, Sigmoid activation) and an output layer (10 neurons, Softmax).
* **Compilation:** Trained using Stochastic Gradient Descent (SGD) and Mean Squared Error (MSE) loss over 200 epochs.



### 🏗️ 3. Deep Neural Networks (DNN)

* **File:** `DNN.ipynb`
* **Focus:** Multi-Layer Architectures & Regularization
* **Description:** Scales up the foundational concepts into deep architectures . This lab improves upon the shallow network by adding depth and introducing modern deep learning techniques to achieve ~97% validation accuracy on the MNIST dataset.
* **Architecture & Training:**
* **Model:** Sequential architecture with **three** hidden layers (64 neurons each) transitioning to **ReLU** activation functions.
* **Regularization:** Implemented `BatchNormalization` after every hidden layer to stabilize learning, and a `Dropout(0.2)` layer before the output to prevent overfitting.
* **Compilation:** Upgraded the training process by using the `Adam` optimizer and `categorical_crossentropy` loss, requiring only 20 epochs to converge.



---

## 🧮 Technologies & Libraries

* **Python 3.x**
* **NumPy:** For core mathematical operations and function definitions.
* **Matplotlib:** For visualizing activation curves and evaluating data.
* **Keras:** For constructing, summarizing (`plot_model`, `model.summary()`), and training the neural networks.

---

## 🚀 How to Use This Repository

1. **Clone the repository:**
```bash
git clone [https://github.com/Alamodi123/Deep-Learning_LABS.git](https://github.com/Alamodi123/Deep-Learning_LABS.git)
cd Deep-Learning_LABS

```


2. **Install dependencies:**
```bash
pip install numpy matplotlib keras pydot graphviz

```


3. **Launch Jupyter Notebook:**
```bash
jupyter notebook

```


Navigate to the specific `.ipynb` file to run the cells, view the mathematics, and explore the neural network models.
