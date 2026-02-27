# Advance_Brain_Tumor_Classification

# Brain Tumor Image Classification using Deep Learning

## Overview
This project automates the detection and classification of brain tumors from MRI scans using Deep Learning. By utilizing a Convolutional Neural Network (CNN), the model can accurately distinguish between tumorous and non-tumorous brain MRI images, assisting in faster and more reliable medical diagnostics.

## Algorithm & Architecture
* **Deep Learning Model:** Convolutional Neural Network (CNN) based on the **VGG16 architecture**. 
* **Architecture Details:** The model consists of 5 consecutive blocks of `Conv2D` (convolutional) and `MaxPooling2D` layers to extract spatial hierarchies of features from the MRI scans, followed by fully connected dense layers for binary classification.
* **Image Preprocessing:** Utilizes **OpenCV** to automatically detect and crop the brain contours from the raw MRI scans using Gaussian Blurring and Binary Thresholding.
* **Data Augmentation:** Implements Keras's `ImageDataGenerator` to artificially expand the training dataset (handling class imbalances) by generating variations of the images.

## Key Features & Fixes
* End-to-end pipeline: from data loading and augmentation to model training and evaluation.
* Automated directory generation for augmented data to prevent `FileNotFoundError` crashes.
* Optimized memory allocation (converting high-precision `float64` to `float32`) to prevent RAM exhaustion (`MemoryError`) during the training of large image batches.
* Dynamic file-reading scripts to bypass hardcoded filename errors during OpenCV preprocessing.

## Dataset
The dataset consists of MRI scans categorized into two folders:
* `yes/`: MRI scans containing brain tumors.
* `no/`: Healthy brain MRI scans without tumors.
*(Note: The dataset was initially provided as a `.zip` archive and extracted locally).*

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YourUsername/Your_Repo_Name.git](https://github.com/YourUsername/Your_Repo_Name.git)
   cd Your_Repo_Name

#  **2.Create a virtual environment (Recommended):**

python -m venv venv
# Activate on Windows:
.\venv\Scripts\activate
# Activate on Mac/Linux:
source venv/bin/activate

# 3. Install dependencies: **

pip install tensorflow keras numpy pandas matplotlib opencv-python seaborn ipykernel

# ** 4. Run the Notebook:**

Open Advance DL Project Brain Tumor Image Classification.ipynb in VS Code or Jupyter Notebook, select your virtual environment as the kernel, and execute the cells sequentially.