# Retinal Eye Disease Detection using Deep Learning

---

## Abstract
Retinal diseases such as Choroidal Neovascularization (CNV), Diabetic Macular Edema (DME), and DRUSEN are leading causes of vision impairment. Early and accurate detection is essential to prevent irreversible damage.

This project presents a deep learning-based image classification system that automatically detects and categorizes retinal OCT images into four classes:
- CNV  
- DME  
- DRUSEN  
- NORMAL  

Multiple state-of-the-art convolutional neural network architectures are explored to achieve high accuracy and robustness.

---

## Problem Statement
Traditional diagnosis of retinal diseases:
- Requires expert ophthalmologists  
- Is time-intensive  
- Is prone to human error in early stages  

There is a need for an automated, scalable, and reliable diagnostic system.

---

## Objective
- Develop a deep learning model for retinal disease classification  
- Compare performance of multiple CNN architectures  
- Achieve high accuracy on unseen medical data  
- Build a foundation for real-world clinical assistance tools  

---

## Dataset
The dataset consists of labeled Optical Coherence Tomography (OCT) images divided into four categories:
- CNV  
- DME  
- DRUSEN  
- NORMAL  

### Data Distribution
- Training: ~7000 images per class  
- Validation: ~1500 images per class  
- Testing: ~242 images per class  

### Directory Structure
```
train/
val/
test/
```

---

## Model Architectures
The project evaluates four different deep learning architectures:

### 1. VGG16
- Baseline model  
- Deep sequential CNN  
- Strong feature extraction capability  

### 2. ResNet50
- Uses residual connections  
- Enables deeper network training  
- Reduces vanishing gradient problem  

### 3. InceptionV3
- Multi-scale feature extraction  
- Parallel convolution filters  
- Efficient for complex medical patterns  

### 4. MobileNetV2
- Lightweight and efficient  
- Optimized for low-resource environments  
- Suitable for deployment on edge devices  

---

## Methodology

### Data Preprocessing
- Image resizing to uniform dimensions  
- Normalization of pixel values  
- Label encoding  

### Training Configuration
- Loss Function: Categorical Crossentropy  
- Optimizer: Adam  
- Metrics: Accuracy  

### Training Pipeline
1. Load dataset  
2. Apply preprocessing  
3. Initialize model  
4. Train on training data  
5. Validate on validation set  
6. Evaluate on test data  

---

## Evaluation Metrics
- Accuracy  
- Validation Accuracy  
- Loss vs Epoch curves  
- Model comparison across architectures  

---

## Results & Observations
- Deep learning models effectively distinguish between retinal diseases  
- ResNet50 and InceptionV3 show strong performance on complex patterns  
- MobileNetV2 provides a good balance between speed and accuracy  
- Clear separation between NORMAL and diseased classes  

---

## Tech Stack
- Python  
- TensorFlow / Keras  
- NumPy  
- Pandas  
- Matplotlib  
- OpenCV  

---

## Project Structure
```
Retinal-eye-disease-detection/
│── train/
│── val/
│── test/
│── src/
│   └── train.py
│── requirements.txt
│── README.md
```

---

## How to Run
```bash
# Install dependencies
pip install -r requirements.txt

# Run training
python src/train.py
```

---

## Future Scope
- Hyperparameter tuning for improved accuracy  
- Integration with real-time diagnostic systems  
- Deployment as a web/mobile application  
- Use of advanced architectures like EfficientNet  
- Explainable AI for medical interpretability  

---

## Conclusion
This project demonstrates the potential of deep learning in medical imaging. Automated retinal disease detection can significantly enhance diagnostic efficiency, reduce workload on specialists, and enable early intervention.

---

## Note
Made by students for a better and efficient world.

---