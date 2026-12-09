# Gender Classification Using Convolutional Neural Network (CNN)

## 1. Project Overview

Gender Detection Using CNN is an image-classification project that aims to classify facial images into two categories: **Male** and **Female** using deep learning techniques.

The current notebook focuses on loading and preparing facial image data for a CNN-based classification task. It includes image exploration, resizing, label assignment, normalization, and splitting the dataset into training and testing sets.

## 2. Problem Statement

Manually identifying and categorizing a large number of facial images can be time-consuming. This project aims to prepare an automated image-classification workflow that can distinguish between Male and Female facial images using deep learning techniques.

The notebook prepares facial image data for CNN-based classification by resizing images, assigning numerical labels, normalizing pixel values, and splitting the dataset into training and testing sets.

## 3. Project Objectives

- Load facial images from Male and Female categories.
- Explore sample images and their dimensions.
- Resize images to a standard dimension of 150 × 150 pixels.
- Assign numerical labels to each category.
- Convert image data into NumPy arrays.
- Normalize image pixel values.
- Split the dataset into training and testing sets.
- Prepare the data for CNN model development.

## 4. Technologies and Libraries

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations and array manipulation |
| Pandas | Data manipulation |
| Matplotlib | Image visualization |
| OpenCV | Image loading and preprocessing |
| TensorFlow / Keras | Deep learning framework |
| Scikit-learn | Dataset splitting |

## 5. Dataset Description

The dataset is organized into two categories:

- **Female** — facial images assigned label `0`.
- **Male** — facial images assigned label `1`.

### Expected folder structure

```text
Gender/
├── Female/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
└── Male/
    ├── image1.jpg
    ├── image2.jpg
    └── ...
```

### Label encoding

| Category | Label |
|---|---:|
| Female | 0 |
| Male | 1 |

## 6. Image Preprocessing

The notebook performs the following preprocessing steps:

- Loads images from the Female and Male folders.
- Resizes images to **150 × 150** pixels.
- Assigns labels to the two categories.
- Converts the image collection and labels into NumPy arrays.
- Normalizes pixel values by dividing by `255`.
- Splits the data into training and testing sets using an 80:20 split.

## 7. Project Workflow

```text
Facial Image Dataset
        |
        v
    Load Images
        |
        v
 Explore Sample Images
        |
        v
 Resize Images (150 x 150)
        |
        v
 Assign Labels (Female: 0, Male: 1)
        |
        v
 Convert to NumPy Arrays
        |
        v
 Normalize Pixel Values
        |
        v
 Train-Test Split (80:20)
        |
        v
 Data Prepared for CNN Development
```

## 8. Repository Contents

```text
Gender-Detection-CNN/
├── Gender_Detection_CNN.ipynb
└── README.md
```

The dataset is not included in this repository. Obtain the dataset separately and arrange it using the folder structure shown above.

## 9. Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/Gender-Detection-CNN.git
```

### Step 2: Navigate to the project folder

```bash
cd Gender-Detection-CNN
```

### Step 3: Install the required libraries

```bash
pip install numpy pandas matplotlib opencv-python tensorflow scikit-learn
```

### Step 4: Prepare the dataset

Create a `Gender` folder containing `Female` and `Male` subfolders, and place the corresponding images inside them.

### Step 5: Configure dataset paths

Update the paths in the notebook to match your local dataset location. For example:

```python
female_path = "Gender/Female/"
male_path = "Gender/Male/"
```

Use the variable names already present in your notebook when updating the paths.

### Step 6: Run the notebook

Open `Gender_Detection_CNN.ipynb` in Jupyter Notebook or Google Colab and run the cells in order.

## 10. Current Project Status

The notebook currently covers the **data-loading and preprocessing stage**, including:

- Importing the required libraries.
- Defining dataset paths and retrieving image filenames.
- Loading and exploring sample images.
- Loading Female and Male images and assigning labels.
- Converting images and labels into NumPy arrays.
- Normalizing image pixel values.
- Splitting the dataset into training and testing sets.

**Note:** The uploaded notebook ends after the train-test split. CNN model construction, training, evaluation, and prediction are not included in the current notebook.

## 11. Future Enhancements

- Build a CNN architecture using suitable 2D convolution and pooling layers.
- Compile and train the CNN model.
- Evaluate model performance using appropriate classification metrics.
- Visualize training and validation accuracy and loss.
- Predict the category of new facial images.
- Develop a simple interface for image-based prediction.

## 12. Conclusion

This project demonstrates the initial stages of a deep learning image-classification workflow. The image-loading and preprocessing steps prepare the facial image dataset for subsequent CNN model development and evaluation.

---


👩‍💻 Author

Saisowmya Neela

B.Tech – Information Technology

Interested in Data Science, Artificial Intelligence, Machine Learning, Natural Language Processing, and Generative AI.

GitHub: https://github.com/neelasaisowmya

LinkedIn: https://www.linkedin.com/in/saisowmyaaneela/

⭐ If you find this project interesting, consider giving this repository a star!

**Project Domain:** Deep Learning | Computer Vision | Image Classification  
**Programming Language:** Python  
**Framework:** TensorFlow / Keras


