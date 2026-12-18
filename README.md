# Arabic-Indic Handwritten Number Recognition

A computer vision and deep learning project for recognizing handwritten Arabic-Indic digits (٠–٩) from images. The system is designed to preprocess handwritten input, identify individual digits, and combine the predictions into a complete number.

## Project Overview

Handwritten number recognition is challenging because writing styles, digit shapes, spacing, and image quality vary between writers. This project explores deep-learning-based digit classification together with image-processing techniques for handling multi-digit numbers.

## Features

- Recognition of Arabic-Indic digits: ٠ ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩.
- Image preprocessing to prepare handwritten input for classification.
- Digit segmentation for multi-digit handwritten numbers.
- Prediction of individual digits and combination into a complete number.
- A notebook-based workflow for data preparation, model training, evaluation, and inference.
- Live-camera recognition workflow using OpenCV can be used to capture a frame and pass it through the recognition pipeline.

## Models

### Custom CNN
A convolutional neural network trained to classify the ten Arabic-Indic digit classes. Convolution and pooling layers learn visual patterns such as strokes, curves, and digit shapes.

### ResNet18 (Transfer Learning)
A ResNet18-based transfer-learning approach adapted to the digit-classification task by replacing its final classification layer for ten classes.

The notebook contains the model workflow. Compare the models using the same held-out test set for a fair evaluation.

## Dataset

The repository includes dataset-related files and image folders. The notebook uses the dataset paths and labels defined in its data-loading cells.

Expected classes:

| Label | Digit |
|---:|:---:|
| 0 | ٠ |
| 1 | ١ |
| 2 | ٢ |
| 3 | ٣ |
| 4 | ٤ |
| 5 | ٥ |
| 6 | ٦ |
| 7 | ٧ |
| 8 | ٨ |
| 9 | ٩ |

If you move the dataset folders, update the corresponding paths in the notebook.

## Repository Structure

```text
Arabic-Indic-Handwritten-Number-Recognition/
├── Book1.csv
├── Vision_Project_final_fixed.ipynb
├── data/
├── data numbers/
├── models/
└── results/
```

The folders contain the project data, digit images, model artifacts, and result files respectively. The exact contents may vary as the project is updated.

## Requirements

- Python 3.9 or newer
- Jupyter Notebook or JupyterLab
- PyTorch
- torchvision
- OpenCV
- NumPy
- pandas
- Matplotlib
- scikit-learn

Install the common dependencies:

```bash
pip install numpy pandas matplotlib opencv-python torch torchvision scikit-learn jupyter
```

If a `requirements.txt` file is added later, install dependencies with:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/TomasAyman/Arabic-Indic-Handwritten-Number-Recognition.git
   cd Arabic-Indic-Handwritten-Number-Recognition
   ```

2. Install the dependencies listed above.
3. Open the main notebook:

   ```bash
   jupyter notebook Vision_Project_final_fixed.ipynb
   ```

4. Run the notebook cells in order.
5. Confirm that dataset and model paths point to the correct folders before training or inference.

You can also open the notebook in Google Colab after uploading the repository or opening the notebook from GitHub.

## Recognition Pipeline

The overall multi-digit recognition workflow is:

1. Load an input image or capture a camera frame.
2. Preprocess the image (for example, grayscale conversion, thresholding, and noise reduction as appropriate).
3. Detect and segment the individual digit regions.
4. Resize and normalize each digit to match the model's input format.
5. Classify each digit with the selected trained model.
6. Arrange the digit predictions in the correct reading order.
7. Combine the predicted digits and display the resulting number.

The exact preprocessing and segmentation operations are implemented in the notebook and should be followed when preparing external input images.

## Live Camera Recognition

For a webcam-based workflow, OpenCV can capture frames using `cv2.VideoCapture()`. A captured frame can then be passed to the same preprocessing, segmentation, and prediction functions used for image input.

Basic camera initialization:

```python
import cv2

cap = cv2.VideoCapture(0)
```

Use the appropriate camera index for your device, and release the capture with `cap.release()` when finished. Camera support depends on the camera being available to the runtime (local computer or connected device).

## Evaluation

Evaluate each model on data that was not used during training. Useful metrics include:

- Accuracy
- Precision, recall, and F1-score
- Confusion matrix
- Complete-number accuracy for multi-digit inputs

For multi-digit recognition, inspect segmentation and digit-ordering errors as well as classification errors.

## Notes

- Check the notebook for the exact dataset format, preprocessing configuration, model checkpoints, and inference function names.
- Model performance values should be reported only from actual experiment outputs.
- This README describes the repository at a usage and architecture level; paths and commands may need adjustment if the project structure changes.

## Author

**Thomas Ayman**
**غ**
**Youssef Magdy**

**youssef Saeed**

** Abdlrhman Foly  **

** Abdlrhman Ahmed  **

## Repository

[GitHub Repository](https://github.com/TomasAyman/Arabic-Indic-Handwritten-Number-Recognition)
