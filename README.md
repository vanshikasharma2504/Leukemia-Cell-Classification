# 🧬 Explainable Leukemia Cell Classification Using Transfer Learning

## 📌 Project Overview

This project focuses on classifying microscopic blood smear images into Acute Lymphoblastic Leukemia (ALL) and normal (HEM) cell categories using Deep Learning and Transfer Learning techniques.

The project uses pretrained Convolutional Neural Networks (CNNs) to extract meaningful image features and perform binary classification.

Beyond classification performance, the project also investigates model robustness under different image-quality conditions and explainability using Grad-CAM.

The primary objective is to develop a framework that evaluates not only how accurately a model classifies images but also how reliably and consistently it makes predictions.

## 🎯 Research Objectives

- Develop a deep learning framework for ALL and HEM cell classification.
- Apply transfer learning using pretrained CNN architectures.
- Compare different deep learning architectures.
- Evaluate model robustness against image-quality variations.
- Use Grad-CAM to understand which image regions influence model predictions.
- Analyze the stability of explanations under image perturbations.

## 📂 Dataset Information

The project uses the **C-NMC 2019 dataset**, containing microscopic blood smear images.

**Classification Categories:**

- **ALL (Acute Lymphoblastic Leukemia):** Leukemia-affected cell images.
- **HEM (Hematologically Normal):** Normal cell images.

The task is formulated as a binary image classification problem.

## 🛠️ Technologies and Frameworks

- Python
- PyTorch
- TensorFlow / Keras (where applicable)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV
- Google Colab
- Grad-CAM

## ⚙️ Methodology

### 1. Data Preparation

- Loaded microscopic blood smear images from the C-NMC 2019 dataset.
- Prepared images for deep learning.
- Resized images to 224 × 224 pixels.
- Converted images into RGB format.
- Organized images into ALL and HEM categories.

### 2. Transfer Learning

The project primarily uses **EfficientNetB0** with pretrained ImageNet weights.

The pretrained convolutional feature extractor is kept frozen, while a classification head is added for the binary classification task.

The classification architecture includes:

- Pretrained EfficientNetB0 feature extractor.
- Global Average Pooling.
- Dropout layer (0.25).
- Sigmoid output layer for binary classification.

**Training Configuration:**

- Loss Function: Binary Cross-Entropy (BCE).
- Optimizer: Adam.
- Input Image Size: 224 × 224.
- Output: Binary classification (ALL / HEM).

### 3. Model Comparison

The project also considers other pretrained architectures:

- EfficientNetB0
- ResNet50
- DenseNet121

These architectures are used for comparative evaluation of classification performance.

### 4. Model Evaluation

The EfficientNetB0 model was evaluated using:

- Accuracy
- ROC-AUC
- Macro F1-score
- Class-wise precision and recall
- Confusion Matrix

**EfficientNetB0 Validation Results:**

| Metric | Result |
|---|---:|
| Accuracy | 75.91% |
| ROC-AUC | 76.18% |
| Macro F1-score | 70.16% |
| HEM Recall | 51.92% |
| ALL Recall | 86.61% |

These results show better recall for ALL images than for HEM images, highlighting the importance of class-wise evaluation.

## 🔬 Robustness Analysis

An important part of this project is evaluating how image-quality variations affect model predictions.

A stratified subset of 600 images was used for robustness evaluation without retraining the model.

The following image perturbations were investigated:

- Brightness changes
- Contrast changes
- Gaussian noise
- Image blurring

**Key Observation:**

Image blurring caused a substantial reduction in classification performance.

The model achieved approximately 75.67% accuracy on clean images, while accuracy dropped to approximately 40.83% under the strongest evaluated blur condition.

This demonstrates that image quality can significantly influence model reliability.

## 🧠 Explainable AI Using Grad-CAM

Deep learning models are often considered black-box systems because it can be difficult to understand why they make particular predictions.

To address this, the project uses **Grad-CAM (Gradient-weighted Class Activation Mapping)**.

Grad-CAM generates heatmaps that highlight image regions contributing to a model's prediction.

It helps investigate whether the model focuses on relevant cellular regions rather than unrelated image areas.

### Grad-CAM Stability Analysis

The project also evaluates whether explanations remain consistent when image quality changes.

The following metrics are used:

| Metric | Purpose |
|---|---|
| Pearson Correlation | Measures similarity between heatmap patterns |
| MAE | Measures average difference between heatmaps |
| Top-20% IoU | Measures overlap between the most important highlighted regions |

The analysis indicates that brightness and contrast changes generally preserve higher explanation similarity, whereas noise and blurring can reduce explanation stability.

**Limitation:** Grad-CAM explanations are relatively coarse because the underlying convolutional feature maps have limited spatial resolution (7 × 7).

## ⚠️ Challenges and Limitations

### Challenges

- Handling microscopic blood smear images.
- Learning useful image features using transfer learning.
- Evaluating performance across both ALL and HEM classes.
- Testing model robustness under image-quality variations.
- Understanding and evaluating model explanations.

### Limitations

- The validation performance indicates scope for improvement.
- HEM classification recall is lower than ALL classification recall.
- Strong image blurring significantly affects model performance.
- Grad-CAM heatmaps have limited spatial resolution.
- The evaluation is based on a research dataset and does not establish clinical reliability.

## 🚀 Future Scope

- Fine-tuning pretrained CNN architectures.
- Improving class-wise classification performance.
- Evaluating robustness under additional image-quality conditions.
- Exploring more detailed explainability techniques.
- Testing generalization across independent datasets.
- Improving explanation stability.

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Download or access the C-NMC 2019 dataset according to its usage requirements.
4. Update dataset paths in the notebook.
5. Install the required Python libraries.
6. Execute the notebook cells sequentially.

## 📁 Repository Structure

```text
Leukemia-Cell-Classification/
│
├── Leukemia_EfficientNetB0_Working.ipynb
├── README.md
└── .gitignore
```

## 👩‍💻 Author

**Vanshika Sharma**

Integrated M.Tech – Computer Science and Engineering  
Specialization: Computational and Data Science

GitHub: https://github.com/vanshikasharma2504

---

**Disclaimer:** This project is an academic research prototype intended for machine learning experimentation. It is not a clinically validated diagnostic system and should not be used for medical diagnosis.
