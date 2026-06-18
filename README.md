# Glaucoma Detection from Retinal Fundus Images Using a Quality-Aware Convolutional Neural Network

## Project Overview
This project aims to detect glaucomatous optic neuropathy (GON) from retinal fundus images using Convolutional Neural Networks (CNN). Two models were developed and compared:

- Baseline CNN
- Quality-Aware CNN

The quality-aware model incorporates image quality scores to improve robustness against variations in fundus image quality.

---

## Dataset
This study uses the **Hillel Yaffe Glaucoma Dataset (HYGD)**.

Dataset characteristics:
- 747 retinal fundus images
- 288 patients
- 548 GON+ images
- 199 GON− images
- Quality score range: 1–10

Dataset structure:

```text
Images/
Labels.csv
```

---

## Methodology

### Data Preparation
- Image resizing (224 × 224)
- Normalization
- Tensor conversion
- Patient-level split (70/15/15)

### Models
1. **Baseline CNN**
   - Convolution layers
   - Batch normalization
   - ReLU activation
   - Max pooling
   - Dropout

2. **Quality-Aware CNN**
   - Same architecture as baseline
   - Quality-based loss weighting

---

## Training Configuration
- Optimizer: Adam
- Learning rate: 0.0001
- Batch size: 32
- Maximum epochs: 50
- Early stopping (patience = 5)
- Weight decay = 1e-4

---

## Evaluation Metrics
The models were evaluated using:

- Accuracy
- Precision
- Recall (Sensitivity)
- Specificity
- F1-score
- ROC-AUC
- Confusion Matrix

---

## Repository Structure

```text
glaucoma-detection-hygd/
│── Projek Kuis PPM_Kelompok 5_Kode.ipynb
│── Projek Kuis PPM_Kelompok 5_Kode.pdf
│── best_baseline_cnn.pth
│── best_quality_aware_cnn.pth
│── CNN_Comparison.xlsx
│── README.md
```

---

## Results
The performance comparison between the baseline CNN and quality-aware CNN is provided in `CNN_Comparison.xlsx`.

---

## Conclusion
This project investigates whether incorporating image quality information can improve automated glaucoma detection performance using retinal fundus images.

---

## Author
[Hanika Fitriani]
[Teuku Fathan Luthfian Syahdani]
[Kalysha Aufa Rachmaniasari]
[Yuera Elisabeth Simbolon]
