# Handwriting Recognition System

A deep learning-based handwriting recognition system built using **Python and PyTorch**. The project explores handwritten character, digit, symbol, and word recognition through trained neural network models and an interactive web interface.

## Overview

Handwriting recognition is a computer vision task that involves interpreting handwritten inputs and converting them into machine-readable text.

This project implements a handwriting recognition pipeline using the EMNIST dataset and custom-trained deep learning models. It includes model training, label mapping, prediction, evaluation, and an interactive interface for testing handwritten inputs.

## Features

- **Letter Recognition:** Recognizes handwritten English alphabet characters.
- **Digit Recognition:** Supports handwritten digit recognition.
- **Symbol Recognition:** Extends character recognition to supported symbols.
- **Word Recognition:** Includes a separately trained word recognition model.
- **Interactive Interface:** Provides a web-based interface for handwriting input and predictions.
- **Model Evaluation:** Includes confusion matrices, per-class performance metrics, and latency testing.

## Demo

See the `demos/` directory for visual examples of the recognition system.

### Letter Recognition

![Letter Recognition Demo](demos/images/letter_recognition.png)

### Digit Recognition

![Digit Recognition Demo](demos/images/digit_recognition.png)

### Symbol Recognition

![Symbol Recognition Demo](demos/images/symbol_recognition.png)

### Word Recognition

![Word Recognition Demo](demos/images/word_recognition.png)

### Application Interface

![Application Screenshot](demos/screenshots/application.png)

## Project Structure

```text
letter_recognition/
│
├── src/
│   ├── main.py
│   ├── train.py
│   ├── build_labels.py
│   └── emnist_symbols_dataset.py
│
├── models/
│   ├── letter_recognizer_final.pth
│   ├── letter_digit_symbol_recognizer_final.pth
│   ├── model_final.pth
│   └── word_model.pth
│
├── labels/
│   ├── labels.json
│   └── word_labels.json
│
├── results/
│   ├── figures/
│   ├── per_class_metrics.txt
│   └── latency_test.py
│
├── demos/
│   ├── images/
│   └── screenshots/
│
├── static/
│   └── index.html
│
├── README.md
├── requirements.txt
└── .gitignore
```

*Dataset files and training archives are excluded from version control.*

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning and model training |
| NumPy | Numerical operations |
| Pillow (PIL) | Image processing |
| FastAPI | Backend application |
| HTML, CSS, JavaScript | Frontend interface |
| EMNIST | Handwritten character dataset |
| Git & GitHub | Version control |

## Model Evaluation

The project includes evaluation tools and visualizations to analyze model performance.

Available evaluation artifacts:

- Confusion matrix
- Top classification errors
- Per-class precision, recall, and F1-score
- Prediction latency measurements

See the `results/` directory for evaluation outputs.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/AayushKshetrii/letter-recognition-word-level.git
cd letter-recognition-word-level
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python src/main.py
```

The application entry point and launch instructions may need adjustment depending on the final FastAPI configuration.

## Dataset

The project uses the EMNIST dataset for handwritten character recognition and the IAM dataset for word-level handwriting recognition.

Dataset files are not included in this repository due to their size and distribution considerations.

Please obtain the datasets from their respective official sources:

- [EMNIST Dataset](https://www.nist.gov/itl/products-and-services/emnist-dataset)
- [IAM Handwriting Database](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database)

## Future Improvements

- Improve recognition accuracy across visually similar characters.
- Enhance robustness to different handwriting styles.
- Improve word-level recognition.
- Optimize inference latency.
- Expand the interactive interface.
- Explore more advanced deep learning architectures.

## Author

**Aayush Kshetrii**

Electronics, Communication & Information Engineering  
Tribhuvan University, Institute of Engineering  
Pulchowk Campus

---

If you find this project interesting, feel free to explore the repository and its implementation.
