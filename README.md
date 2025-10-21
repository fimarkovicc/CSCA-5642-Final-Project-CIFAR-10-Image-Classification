# CSCA 5642 – Introduction to Deep Learning

## Final Project: CIFAR-10 Image Classification

### Author

**Name:** Filip Markovic
**Course:** CSCA 5642 – Introduction to Deep Learning  
**Institution:** University of Colorado Boulder

---

## Project Overview

This project focuses on **image classification using deep learning**, applying **Convolutional Neural Networks (CNNs)** to the **CIFAR-10 dataset**.  
The main goal is to build, train, and evaluate models that classify images into ten categories such as airplanes, cats, and trucks.

The work includes:

- Exploratory Data Analysis (EDA)
- Model development (baseline and improved CNNs)
- Performance comparison
- Discussion and conclusions

This project fulfills the requirements of the **CSCA 5642 Final Project**, which emphasizes end-to-end deep learning workflow, model experimentation, and interpretability.

---

## Dataset

**Dataset:** [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)

- **Source:** TensorFlow / Keras built-in dataset
- **Size:** 60,000 images (50,000 training + 10,000 testing)
- **Image Resolution:** 32 × 32 pixels
- **Classes:** 10 (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck)
- **License:** Research/academic use

---

## Project Structure

```
cifar10-deeplearning-project
├── CSCA5642_FinalProject_CIFAR10_Image_Classification.ipynb
├── README.md
└── requirements.txt
```

---

## Environment Setup

You can run this notebook locally or in **Google Colab**.

### Option 1: Google Colab (recommended)

1. Upload the `.ipynb` notebook to Colab.
2. Set **Runtime → Change runtime type → GPU**.
3. Install dependencies (if needed):
   ```python
   !pip install tensorflow matplotlib seaborn scikit-learn pandas
   ```
4. Run all cells sequentially.

### Option 2: Local environment

1. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # venv\Scripts\activate on Windows
   ```
2. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook or VS Code and open the `.ipynb` file.

---

## Model Architecture

### **Baseline CNN**

- 3 convolutional layers + max pooling
- Dense layer with dropout
- Optimizer: Adam
- Achieved **~73% test accuracy**

### **Improved CNN**

- Added **data augmentation**, **batch normalization**, and **dropout**
- Improved stability and generalization
- Achieved **~84% test accuracy**

---

## Results Summary

| Model        | Key Features                    | Test Accuracy | Notes                                  |
| ------------ | ------------------------------- | ------------- | -------------------------------------- |
| Baseline CNN | Simple ConvNet, no augmentation | ~73%          | Some overfitting observed              |
| Improved CNN | Data augmentation, BN, dropout  | ~84%          | Smoother convergence, less overfitting |

**Main takeaways:**

- Data augmentation and batch normalization significantly improved generalization.
- Most misclassifications occurred between visually similar categories (e.g., cats vs dogs).
- Future improvements could include transfer learning or Vision Transformers (ViT).

---

## Discussion & Conclusions

- The improved CNN achieved an **~11% gain** over the baseline model.
- Regularization and data diversity were key to better performance.
- CIFAR-10’s low resolution limits accuracy; higher-resolution datasets or pretrained models would likely yield better results.
- Ethical considerations include bias awareness and responsible AI deployment.

---

## Future Work

Potential extensions:

- Implement **transfer learning** using ResNet or EfficientNet.
- Experiment with **CutMix**, **MixUp**, or **label smoothing**.
- Use **cosine learning rate scheduling** for smoother optimization.
- Explore **Vision Transformers (ViT)** for comparative analysis.

---

## References

- Krizhevsky, A. (2009). _Learning Multiple Layers of Features from Tiny Images_. CIFAR-10 Dataset.
- TensorFlow/Keras CIFAR-10 documentation: https://www.tensorflow.org/api_docs/python/tf/keras/datasets/cifar10

---

## Acknowledgements

This project was completed as part of **CSCA 5642: Introduction to Deep Learning**, demonstrating full-cycle model development, evaluation, and presentation of results.
