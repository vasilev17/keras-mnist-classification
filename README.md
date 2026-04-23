# Handwritten Digit Classification with Keras

**Theme:** Building an image recognition neural network

---
### 1. Dataset Description
For this project, the classic **MNIST** (Modified National Institute of Standards and Technology) dataset is used. It is the "gold standard" for testing computer vision algorithms and is accessible via platforms like Kaggle or directly through the Keras API.

* **Content:** 70,000 images of handwritten digits (0 through 9). The data is split into 60,000 for training and 10,000 for testing.
* **Format:** Each image is 28x28 pixels, in grayscale.

---
### 2. Model Description
The model is built using the Keras **Sequential API**. The architecture is designed to be lightweight and efficient:

* **Flatten Layer:** Transforms the 2D image matrix (28x28) into a 1D array (784 pixels).
* **Dense Layer (Hidden):** A fully connected layer with 128 neurons and the `ReLU` (Rectified Linear Unit) activation function, which introduces non-linearity.
* **Dropout Layer:** Set to 20% (0.2). This serves as a regularizer to prevent overfitting by randomly ignoring neurons during training.
* **Dense Layer (Output):** 10 neurons (one for each digit) using the `Softmax` function, which converts the output into a percentage probability.

---
### 3. Results
The model is trained using the **Adam** optimizer and the `sparse_categorical_crossentropy` loss function. </br>After **5 epochs** accuracy of **≈98%** is reached.