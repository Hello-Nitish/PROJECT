# Face Recognition with an SVM Classifier

A Jupyter notebook that loads face images of three people, converts them to grayscale, and trains a Support Vector Machine (SVM) to tell them apart.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

---

## 📖 Overview

The notebook (`project roll no 40.ipynb`) runs these steps:

1. Load up to 50 face images for each of three people.
2. Show sample images and convert them to grayscale.
3. Flatten the images into feature vectors and shuffle them.
4. Split the data 80/20 into training and test sets.
5. Train an `sklearn.svm.SVC` classifier and predict on the test set.
6. Report the accuracy with `sklearn.metrics.accuracy_score`.

The final cells print the test accuracy, so you can see the result after running the notebook.

---

## 🛠️ Tech stack

Libraries used in the notebook: `numpy`, `pandas`, `matplotlib`, `scikit-image`, `opencv-python`, `scikit-learn`.

---

## 🚀 Getting started

### 1. Install the dependencies

```bash
pip install numpy pandas matplotlib scikit-image opencv-python scikit-learn jupyter
```

### 2. Add your dataset

The dataset is **not** included in this repository. The notebook reads images from `/content/contents/...`, which is the layout used on Google Colab. To run it elsewhere, change those paths to your local dataset folders.

### 3. Run the notebook

```bash
jupyter notebook "project roll no 40.ipynb"
```

Or open it in Google Colab and upload your images to the same folder layout.

> **Note:** Use only face images you have permission to use. Keep personal photos out of public repos.

---

## 📁 Repository

```text
├── README.md
└── project roll no 40.ipynb   # Notebook: data loading, preprocessing, SVM training and evaluation
```

---

## 👤 Author

**Nitish Kumar P**
