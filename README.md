# Smart Waste Management System

This project was developed at SRM as a smart waste management solution that uses Machine Learning to classify waste into different categories and support efficient waste segregation.

The system helps improve recycling efficiency by automatically identifying the type of waste from images.

## Features
- Image-based waste classification
- Data preprocessing and image augmentation
- Convolutional Neural Network (CNN) model training
- Model evaluation using accuracy and confusion matrix
- Real-time prediction on new images
- Visualization of training performance

## Technologies Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Methodology
- Collect and organize waste image dataset
- Perform image resizing and normalization
- Apply data augmentation techniques
- Split dataset into training and testing sets
- Build CNN architecture for classification
- Train the model using training dataset
- Evaluate performance using test dataset
- Generate predictions for new waste images

## Model Pipeline
- Image Loading
- Preprocessing
- Data Augmentation
- CNN Model Training
- Evaluation
- Prediction

## Waste Categories
- Organic Waste
- Plastic
- Paper
- Metal
- Glass
- E-Waste (if included in dataset)

## Results
- Successfully classified waste images into predefined categories
- Achieved strong training accuracy
- Demonstrated effective waste segregation capability

## Project Structure
smart-waste-management/
│
├── dataset/
├── preprocessing.py
├── model_training.py
├── predict.py
├── requirements.txt
└── README.md

## How to Run

Install dependencies:

```bash
pip install tensorflow opencv-python numpy pandas matplotlib scikit-learn
```

Train the model:

```bash
python model_training.py
```

Run prediction:

```bash
python predict.py
```

## Example Usage
- Upload an image of waste material
- The system predicts its category
- Output helps in proper disposal and recycling
