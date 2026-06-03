# Multimodal CNN-BiLSTM Framework for Human Emotion and Behavioural State Recognition Using Facial Expressions and EEG Signals

## Overview

This repository contains the **datasets** used in the research study titled:

> **Multimodal CNN-BiLSTM Framework for Human Emotion and Behavioural State Recognition Using Facial Expressions and EEG Signals**

The study has been submitted to the **Information Fusion** journal and is **currently under review**.

This repository is intended as a companion data archive for reproducibility and reference. It does not include model code or training scripts only the raw and pre-organized data employed in the experiments described in the manuscript.

---

## Datasets

Two publicly available benchmark datasets are included. Both were obtained from Kaggle and are cited in the research article with their original academic references.

### 1. FER-2013 (Facial Expression Recognition)

| Item | Details |
|------|---------|
| **Source (Kaggle)** | [FER-2013 on Kaggle](https://www.kaggle.com/datasets/msambare/fer2013) |
| **Modality** | Grayscale facial expression images (48×48 pixels) |
| **Classes** | Angry, Disgust, Fear, Happy, Neutral, Sad, Surprise (7 emotions) |
| **Citation** | I. J. Goodfellow, D. Erhan, P. L. Carrier, A. Courville, M. Mirza, B. Hamner, W. Cukierski, Y. Tang, D. Thaler, D.-H. Lee, Y. Zhou, C. Ramaiah, F. Feng, R. Li, X. Wang, D. Athanasakis, J. Shawe-Taylor, M. Milakov, J. Park, R. Ionescu, M. Popescu, C. Grozea, J. Bergstra, J. Xie, L. Romaszko, B. Xu, Z. Chuang, and Y. Bengio. *Challenges in representation learning: A report on three machine learning contests.* Neural Networks, 64:59–63, 2015. Special Issue on "Deep Learning of Representations". |

### 2. DREAMER (EEG and ECG Emotion Recognition)

| Item | Details |
|------|---------|
| **Source (Kaggle)** | [DREAMER on Kaggle](https://www.kaggle.com/datasets/phhasian0710/dreamer) |
| **Modality** | EEG and ECG signals recorded during emotion-eliciting audiovisual stimuli |
| **Citation** | S. Katsigiannis, N. Ramzan, "DREAMER: A Database for Emotion Recognition Through EEG and ECG Signals from Wireless Low-cost Off-the-Shelf Devices," *IEEE Journal of Biomedical and Health Informatics*, vol. 22, no. 1, pp. 98–107, Jan. 2018. doi: [10.1109/JBHI.2017.2688239](https://doi.org/10.1109/JBHI.2017.2688239) |

---

## Repository Structure

```
human_emotion_detection/
├── README.md                 # This file
├── LICENSE                   # Dataset licensing notice (Kaggle terms)
├── fer2013.zip               # Archived FER-2013 dataset (~61 MB)
├── dreamer.zip               # Archived DREAMER dataset (~847 MB)
└── datasets/
    ├── fer2013/             # Extracted FER-2013 images (train / test splits)
    │   ├── train/
    │   │   ├── angry/
    │   │   ├── disgust/
    │   │   ├── fear/
    │   │   ├── happy/
    │   │   ├── neutral/
    │   │   ├── sad/
    │   │   └── surprise/
    │   └── test/
    │       ├── angry/
    │       ├── disgust/
    │       ├── fear/
    │       ├── happy/
    │       ├── neutral/
    │       ├── sad/
    │       └── surprise/
    └── dreamer/              # Extracted DREAMER MATLAB database
        ├── DREAMER.mat
        └── dreamer/
            └── DREAMER.mat
```

### File Descriptions

| Path | Description |
|------|-------------|
| `fer2013.zip` | Compressed archive of the FER-2013 facial expression dataset as obtained from Kaggle. Use this file to restore the dataset if the extracted folder is removed. |
| `dreamer.zip` | Compressed archive of the DREAMER EEG/ECG emotion database as obtained from Kaggle. |
| `datasets/fer2013/` | Extracted FER-2013 data organized into **train** and **test** splits. Each split contains one subdirectory per emotion class with grayscale PNG images. |
| `datasets/fer2013/train/` | Training split (~28,709 images across 7 classes). |
| `datasets/fer2013/test/` | Test split (~7,178 images across 7 classes). |
| `datasets/dreamer/DREAMER.mat` | MATLAB file containing the full DREAMER database (EEG, ECG, stimulus metadata, and participant ratings). |
| `datasets/dreamer/dreamer/DREAMER.mat` | Duplicate copy of the DREAMER `.mat` file from the nested archive layout on Kaggle. |


---

## Usage Notes

1. **Extracting archives**: If `datasets/` is empty or incomplete, unzip `fer2013.zip` and `dreamer.zip` into the project root or into `datasets/` as needed.
2. **Licensing**: Both datasets are governed by the licenses listed on their official Kaggle repositories. See [LICENSE](LICENSE) for details, links, and citations. Users should cite the references above when using this data.
3. **Research correspondence**: For questions about the manuscript or experimental setup, refer to the corresponding author listed in the submitted Information Fusion article once published.

---

## Citation

If you use this data repository in your work, please cite both the original dataset papers (listed above).
