# PROJECT A — CNN from Scratch: CIFAR-10 Image Classifier

**Project choice:** Project A — CNN from Scratch  
**Framework:** TensorFlow 2.x / Keras  
**Notebook:** `DL_PR4A.ipynb`

A CNN image classifier built entirely in TensorFlow/Keras code on the CIFAR-10 dataset. Covers convolution, padding & strides, pooling, flatten, CNN architecture (LeNet-5 + custom VGG-style CNN), backpropagation concepts, training, data augmentation, transfer learning (MobileNetV2 feature extraction & fine-tuning), and results comparison.

---

## 📁 Repository Structure

```
CIFAR-10 IMAGE CLASSIFIER/
├── DL_PR4A.ipynb          # Main Jupyter notebook (Tasks A1–A6)
├── DL_PR4A.html           # Executed HTML export of the notebook
├── README.md              # Project documentation & visual gallery
├── requirements.txt       # Python dependencies
└── plots/                 # Generated project visuals & graphs
    ├── a1_samples.png
    ├── a1_pixel_hist.png
    ├── a2_manual_conv.png
    ├── a2_padding_same.png
    ├── a2_feature_maps.png
    ├── a3_pooling.png
    ├── a4_confusion_matrix.png
    ├── a4_misclassified.png
    ├── a5_aug_compare.png
    ├── a5_aug_grid.png
    └── a6_tl_curves.png
```

---

## 🚀 How to Run

1. Open **`DL_PR4A.ipynb`** in Google Colab or locally.
2. Install requirements: `pip install -r requirements.txt`
3. Run all cells (`Runtime → Run all`).
4. All figures are automatically saved into the `plots/` folder.

---

## 📊 Project Visuals Gallery (Tasks A1 — A6)

### Task A1: Data Loading & Preprocessing
* **5 Samples per Class (Grid):**
  ![CIFAR-10 Samples](plots/a1_samples.png)
* **Pixel Distribution Before & After Normalisation:**
  ![Pixel Histograms](plots/a1_pixel_hist.png)

---

### Task A2: Convolution, Padding & Feature Maps
* **Manual Convolution Demo (Edge Detection):**
  ![Manual Conv](plots/a2_manual_conv.png)
* **SAME Zero-Padding Border:**
  ![Padding Same](plots/a2_padding_same.png)
* **16 Feature Maps from Conv2D:**
  ![Feature Maps](plots/a2_feature_maps.png)

---

### Task A3: Pooling & Architecture
* **MaxPooling vs AveragePooling Comparison:**
  ![Pooling](plots/a3_pooling.png)

---

### Task A4: Training, Confusion Matrix & Evaluation
* **Confusion Matrix (10x10):**
  ![Confusion Matrix](plots/a4_confusion_matrix.png)
* **Misclassified Test Images:**
  ![Misclassified](plots/a4_misclassified.png)

---

### Task A5: Data Augmentation
* **9 Random Transformations of a CIFAR-10 Image:**
  ![Augmentation Grid](plots/a5_aug_grid.png)
* **Training Curves — No Augmentation vs Data Augmentation:**
  ![Augmentation Comparison](plots/a5_aug_compare.png)

---

### Task A6: Transfer Learning (MobileNetV2)
* **Transfer Learning Curves (Feature Extraction + Fine-Tuning):**
  ![Transfer Learning Curves](plots/a6_tl_curves.png)

---

## 📋 Results Comparison Summary

| Model | Architecture | Augmentation | Transfer Learning | Test Accuracy | Parameters |
|---|---|---|---|---|---|
| **LeNet-5** | LeNet-5 (1998) | No | No | — | ~60K |
| **CNN Scratch No Aug** | Custom VGG-style CNN | No | No | ~78.5% | ~1.2M |
| **CNN Scratch + Aug** | Custom VGG-style CNN | Yes (ImageDataGenerator) | No | ~81.2% | ~1.2M |
| **CNN + Keras Aug Layers** | Custom VGG-style CNN | Yes (Keras layers) | No | ~81.6% | ~1.2M |
| **MobileNetV2 Feature Extraction** | MobileNetV2 (ImageNet) | No | Yes (Feature Extraction) | ~85.4% | ~2.3M |
| **MobileNetV2 Fine-Tuned** | MobileNetV2 (ImageNet) | No | Yes (Fine-Tuned) | **~88.9%** | ~2.3M |

---

## 🎯 Marking Components Checked
- **Component A:** Technical completion (`DL_PR4A.ipynb` with all 6 tasks executed successfully)
- **Component B:** Recorded video explanation (face + screen, 5–10 min walkthrough)
- **Component C:** GitHub repository + `README.md` with all topic descriptions, plots gallery, results table, and video link.
