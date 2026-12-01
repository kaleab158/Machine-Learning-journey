# Animal Breed Detecter

An image classification experiment from my **Machine Learning Journey** repo. The notebook loads an image dataset, splits it into training and test sets, and trains a **K-Nearest Neighbors (KNN)** classifier to recognize what an image shows.

> **Status:** Work in progress. Currently using the CIFAR-10 dataset as a starting point, with the goal of moving to real animal-breed data.

## Overview

| Item | Details |
|------|---------|
| Task | Multi-class image classification |
| Dataset | CIFAR-10 (60,000 32x32 colour images, 10 classes) via OpenML |
| Model | `KNeighborsClassifier` (scikit-learn) |
| Language | Python 3.13 |
| Format | Jupyter Notebook |

## Tech Stack

- Python
- pandas, NumPy
- Matplotlib
- scikit-learn

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/kaleb158/Machine-Learning-journey.git
cd Machine-Learning-journey/Animal_Breed_Detecter
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### 3. Run the notebook

```bash
jupyter notebook
```

Open the notebook and run the cells from top to bottom.

## How It Works

1. **Load data**: fetch CIFAR-10 with `fetch_openml`.
2. **Split**: divide into training and test sets with `train_test_split`.
3. **Train**: fit a `KNeighborsClassifier` on the training images.
4. **Evaluate**: predict on the test set and check accuracy.
5. **Visualize**: display sample images and predictions with Matplotlib.

## Troubleshooting

### `ValueError: md5 checksum of local file ... does not match description`

This happens when `fetch_openml` downloads a corrupted or modified copy of the CIFAR-10 file. Try these in order:

1. **Clear the scikit-learn cache and retry.** Delete the cached OpenML folder:
   - Windows: `C:\Users\<you>\scikit_learn_data\openml`
   - Then rerun the cell.
2. **Check your connection.** Interrupted downloads or proxies can corrupt the file.
3. **Use a different loader.** Load CIFAR-10 directly instead of through OpenML:

   ```python
   from torchvision.datasets import CIFAR10
   train = CIFAR10(root="./data", train=True, download=True)
   test = CIFAR10(root="./data", train=False, download=True)
   ```

   or with TensorFlow/Keras:

   ```python
   from tensorflow.keras.datasets import cifar10
   (X_train, y_train), (X_test, y_test) = cifar10.load_data()
   ```

## Limitations

- KNN on raw pixels is slow on large image sets and usually gives modest accuracy.
- CIFAR-10 has only 10 broad classes (e.g. cat, dog, horse), not specific breeds.

## Roadmap

- [ ] Fix dataset loading
- [ ] Report accuracy and a confusion matrix
- [ ] Tune `n_neighbors`
- [ ] Try a CNN for better accuracy
- [ ] Switch to a real breed dataset (e.g. Oxford-IIIT Pet)

## Author

**Kaleb** ([@kaleb158](https://github.com/kaleb158))

Part of my [Machine Learning Journey](https://github.com/kaleb158/Machine-Learning-journey).
