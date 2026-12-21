<p align="center">
  <img src=".github/readme/pipeline.svg" width="100%" alt="Pipeline from images to accuracy: load, grayscale, flatten, 80/20 split, train an SVC, 63.3 percent accuracy." />
</p>

# Face Recognition with an SVM Classifier

A Jupyter notebook that loads face images, converts them to grayscale, flattens each image into a feature vector, and trains a Support Vector Machine (SVM) to tell the people in them apart.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

---

## 📖 Overview

The notebook (`project roll no 40.ipynb`) runs these steps:

1. Load 50 face images for each of three image sets.
2. Show sample images and convert them to grayscale.
3. Resize each image to 500×500 and flatten it into a vector of 250,000 values.
4. Label each set, combine them into one table and shuffle it.
5. Split the data 80/20 into training and test sets (120 and 30 rows).
6. Train an `sklearn.svm.SVC` classifier with default settings and predict on the test set.
7. Report the accuracy with `sklearn.metrics.accuracy_score`.

---

## 📈 Result

<img src=".github/readme/svm.svg" width="100%" alt="Scatter plot with a decision boundary between two classes, next to the accuracy result of 63.3 percent." />

The notebook's saved output reports an accuracy of **0.6333 (63.3%)** on the 30 held-out samples. The scatter plot is an illustration of how an SVM separates two classes, drawn with synthetic points. It is not the real face data.

---

## 🔍 How the notebook turns a photo into a prediction

| Stage | What happens | Shape of the data |
| :--- | :--- | :--- |
| Load | `imread` reads up to 50 images per set | 50 colour images |
| Grayscale | `rgb2gray` drops colour, keeping brightness | 50 grayscale images |
| Resize | Every image becomes 500×500 | `(500, 500)` each |
| Flatten | Each image is unrolled into one long row | `(50, 250000)` per set |
| Label and combine | A `label` column is added and the sets are joined and shuffled | one table of labelled rows |
| Split | `train_test_split` with `test_size=0.2` | 120 train, 30 test |
| Train and score | `SVC().fit` then `accuracy_score` | accuracy 0.6333 |

---

## 📝 Notes and limitations

- The notebook processes three sets of 50 images, but only two of them are combined into the final table, and one of those is added twice. The model therefore trains on two labels and 150 rows rather than three labels.
- Because of the repeated rows, some test images also appear in the training data. The 63.3% score is a rough indication, not a clean measurement.
- A cleaner rerun would combine each set once, then split. That is the natural next step for this project.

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
├── .github/readme/            # Animated images used in this README
└── project roll no 40.ipynb   # Notebook: data loading, preprocessing, SVM training and evaluation
```

---

## 👤 Author

**Nitish Kumar P**
