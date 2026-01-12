# Image Classification: Neural Network vs CNN

A comparative analysis of basic Neural Networks and Convolutional Neural Networks for image classification on the CIFAR-10 dataset.

## Project Overview

This project demonstrates the effectiveness of CNNs over traditional Neural Networks for image classification tasks by training and comparing both architectures on the CIFAR-10 dataset.

## Dataset

**CIFAR-10 Dataset**
- 50,000 training images
- 10,000 test images
- Image dimensions: 32×32×3 (RGB)
- 10 object classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

## Project Structure

```
├── cifar10_classification.ipynb    # Main project notebook
├── README.md                        # Project documentation
└── requirements.txt                 # Python dependencies
```

## Requirements

```
tensorflow>=2.12.0
numpy>=1.23.0
matplotlib>=3.7.0
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## Models Implemented

### 1. Neural Network (NN)
- Fully connected architecture
- Flattened image input (3072 features)
- Dense layers with ReLU activation
- Softmax output layer (10 classes)

### 2. Convolutional Neural Network (CNN)
- Convolutional layers with MaxPooling
- Preserves spatial information
- Feature extraction through convolution
- Dense classification head

## Key Findings

The CNN significantly outperforms the basic Neural Network on image classification tasks due to:
- Preservation of spatial relationships in image data
- Local feature detection through convolutional filters
- Parameter efficiency through weight sharing
- Translation invariance

## Usage

1. Clone the repository
2. Install required packages
3. Open `cifar10_classification.ipynb` in Jupyter Notebook or Google Colab
4. Run all cells sequentially

## Results

The notebook includes:
- Training/validation accuracy and loss plots for both models
- Final test accuracy comparison
- Sample predictions with visualizations
- Detailed model performance analysis

## Evaluation Metrics

- Test Accuracy
- Training vs Validation Loss
- Confusion Matrix (optional)
- Sample Prediction Visualizations

## Learning Outcomes

- Understanding the limitations of fully connected networks for image data
- Recognizing the advantages of convolutional architectures
- Practical experience with TensorFlow/Keras for image classification
- Model evaluation and comparison techniques

## Author

Nahin Binte Wohab

## License

This project is created for educational purposes as part of a mini-project assignment.