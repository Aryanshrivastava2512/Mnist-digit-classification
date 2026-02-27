#  MNIST Digit Classification using Neural Networks

##  Author
**Aryanshrivastava2512**

---

##  Project Overview

This project implements a Neural Network model to classify handwritten digits (0–9) using the famous MNIST dataset.

The model is built using TensorFlow/Keras and trained on 60,000 images to accurately recognize handwritten digits.

This project demonstrates:
- Data preprocessing
- Neural network architecture design
- Model training and evaluation
- Accuracy visualization

---

##  Project Structure

```
MNIST-Digit-Classification-using-Neural-Networks/
│
├── MNIST_Digit_classification_using_Neural_Networks.ipynb
├── README.md
└── requirements.txt (optional)
```

---

##  Dataset Information

- Dataset: MNIST
- Training images: 60,000
- Testing images: 10,000
- Image size: 28x28 pixels
- Classes: 10 (digits 0–9)

---

##  Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow
- Keras
- Jupyter Notebook

---

##  How to Clone This Repository

Open terminal or command prompt and run:

```bash
git clone https://github.com/Aryanshrivastava2512/MNIST-Digit-Classification-using-Neural-Networks.git
```

Navigate into the project folder:

```bash
cd MNIST-Digit-Classification-using-Neural-Networks
```

---

##  How to Run the Project

### 1️ Install Required Libraries

```bash
pip install numpy pandas matplotlib tensorflow
```

OR if requirements.txt is available:

```bash
pip install -r requirements.txt
```

---

### 2️ Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
MNIST_Digit_classification_using_Neural_Networks.ipynb
```

Run all cells to train and test the model.

---

##  Model Architecture

- Input Layer: 784 neurons (28x28 flattened)
- Hidden Dense Layer(s): ReLU activation
- Output Layer: 10 neurons (Softmax activation)

---

##  Model Performance

- High training accuracy
- Test accuracy: ~97% to 99% (depending on configuration)
- Efficient digit prediction

---

##  Key Features

✔ Data normalization  
✔ Neural Network implementation  
✔ Model training and evaluation  
✔ Accuracy measurement  
✔ Visualization of results  

---

##  Future Improvements

- Implement Convolutional Neural Network (CNN)
- Add confusion matrix
- Deploy using Flask or Streamlit
- Convert into a web application

---

##  Contributing

Feel free to fork the repository and submit pull requests.

---

##  License

This project is open-source and free to use for educational purposes.

---

If you like this project, give it a star on GitHub!
