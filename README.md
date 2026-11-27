# hindi-ocr
# Hindi Handwritten Character Recognition using Deep Learning

## Project Overview

This project focuses on developing a **Hindi Handwritten Character Recognition System** using Deep Learning and TensorFlow/Keras. The system takes grayscale images of handwritten Hindi characters as input and predicts the corresponding character using a trained neural network model.

The project aims to simplify the recognition of handwritten Hindi text through image processing, data preprocessing, and neural network classification techniques.

The implementation is available in the `project1.ipynb` Jupyter Notebook.

## Technologies Used

- **Python** – Primary programming language.
- **TensorFlow & Keras** – Building, training, and evaluating the deep learning model.
- **NumPy** – Numerical computations and array manipulation.
- **Pandas** – Dataset loading and preprocessing.
- **Scikit-learn** – Data splitting, label encoding, and model evaluation.
- **Matplotlib** – Visualizing training accuracy and loss.

## Project Workflow

### 1. Dataset Loading

The project uses a CSV dataset containing handwritten Hindi character images represented as grayscale pixel values.

The dataset consists of:
- Image identifiers.
- Corresponding Hindi character labels.
- Pixel intensity values representing individual images.

Each image contains 1,024 pixel values, representing a 32 × 32 grayscale image.

### 2. Data Preprocessing

The dataset undergoes the following preprocessing steps:

- Extracting pixel values and corresponding character labels.
- Normalizing pixel values from the range 0–255 to 0–1.
- Converting character labels into one-hot encoded vectors using `LabelBinarizer`.
- Splitting the dataset into 80% training data and 20% testing data.
- Using stratified sampling to maintain class distribution.

### 3. Model Architecture

A Fully Connected Neural Network (FCNN) is implemented using TensorFlow/Keras to classify handwritten Hindi characters.

The architecture consists of:

| Layer | Configuration |
|---|---|
| Input Layer | 1,024 input features |
| Hidden Layer 1 | 512 neurons, ReLU |
| Dropout | 30% |
| Hidden Layer 2 | 256 neurons, ReLU |
| Dropout | 30% |
| Hidden Layer 3 | 128 neurons, ReLU |
| Dropout | 30% |
| Output Layer | Softmax activation |

The Softmax output layer predicts the probability of each Hindi character class.

### 4. Model Training

The model is trained using the following configurations:

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 20
- Batch Size: 64
- Validation Split: 20%

Dropout layers are used to reduce overfitting and improve the model's generalization ability.

### 5. Model Evaluation

The trained model is evaluated using the test dataset.

The evaluation includes:
- Overall classification accuracy.
- Precision.
- Recall.
- F1-score.
- Class-wise classification performance.

Training and validation accuracy and loss graphs are also generated using Matplotlib to analyze the learning process and identify potential overfitting or underfitting.

### 6. Model Saving

After training, the model is saved in HDF5 format as:

`trained_fcnn_model.h5`

This allows the trained model to be reused for future Hindi handwritten character classification without retraining it from scratch.

## Project Structure

```text
Hindi-Handwritten-Character-Recognition/
│
├── project1.ipynb
├── trained_fcnn_model.h5
├── dataset/
│   └── hindi_characters.csv
│
└── README.md
```

*Note: The dataset and trained model should be included in the repository only if you have them available and intend to share them.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Hindi-Handwritten-Character-Recognition
```

### 2. Install Dependencies

```bash
pip install numpy pandas tensorflow scikit-learn matplotlib jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Project

1. Open `project1.ipynb`.
2. Update the dataset file path according to your local directory.
3. Execute the notebook cells sequentially.
4. Train the neural network.
5. Evaluate the model and visualize the training results.
6. Save the trained model.

## Key Features

- Hindi handwritten character classification.
- Grayscale image preprocessing and normalization.
- One-hot encoding of character labels.
- Deep learning-based multiclass classification.
- Dropout-based regularization.
- Training and validation performance visualization.
- Model evaluation using precision, recall, F1-score, and accuracy.
- Saving the trained model for future predictions.

## Future Enhancements

- Implement a Convolutional Neural Network (CNN) using Conv2D and MaxPooling2D layers for better spatial feature extraction.
- Extend the system from individual character recognition to complete Hindi word and sentence recognition.
- Develop a user-friendly web interface for uploading handwritten Hindi images.
- Improve prediction accuracy using data augmentation and hyperparameter tuning.
- Deploy the trained model as a REST API for integration with other applications.

## Important Note

The current implementation uses Dense layers and is therefore a Fully Connected Neural Network (FCNN), rather than a Convolutional Neural Network (CNN). Although the model-building function may be named `create_cnn_model`, its actual architecture is based on fully connected layers.

The dataset paths in the notebook are currently machine-specific Windows paths and must be updated before running the project on another system.

## Author

**Riya Rangwani**

