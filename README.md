<div align="center">

<img src="assets/banner.svg" width="100%" alt="AG News + BERT animated banner"/>

[![Project Status](https://img.shields.io/badge/status-complete-00E5FF?style=flat-square)](https://github.com/Kartikshard/BERT_News_Classification.git)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/)
[![Evaluation](https://img.shields.io/badge/test%20accuracy-92.93%25-00E5FF?style=flat-square)](https://github.com/Kartikshard/BERT_News_Classification.git)

### Fine-tuning BERT for multi-class news classification

</div>

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 📚 Table of Contents

- [🎯 Project Goal](#-project-goal)
- [📦 Dataset](#-dataset)
- [🗺️ Pipeline](#️-pipeline)
- [🔍 Findings](#-findings)
- [🧠 Key Decisions](#-key-decisions)
- [✅ Progress and Roadmap](#-progress-and-roadmap)
- [🚀 Getting Started](#-getting-started)

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 🎯 Project Goal

Fine-tune a pretrained **BERT-base-uncased** model to classify AG News articles into four categories:

| Label | Category |
|---:|---|
| 0 | World |
| 1 | Sports |
| 2 | Business |
| 3 | Sci/Tech |

> **Result:** The trained model achieved **92.93% accuracy on the 7,600-example test set**.

The project covers the practical Transformer workflow: tokenization → fine-tuning → model persistence → inference → evaluation → error analysis.

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 📦 Dataset

Source: [`sh0416/ag_news`](https://huggingface.co/datasets/sh0416/ag_news)

| Split | Rows | Columns |
|---|---:|---|
| Train | 120,000 | `label`, `title`, `description` |
| Test | 7,600 | `label`, `title`, `description` |

The `title` and `description` were combined before BERT tokenization.

The original labels were re-indexed from `1–4` to `0–3` for PyTorch classification.

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 🗺️ Pipeline

```mermaid
flowchart LR
    A[AG News dataset] --> B[Combine title + description]
    B --> C[BERT tokenizer]
    C --> D[Token length analysis]
    D --> E[Padding + truncation<br/>max length 82]
    E --> F[PyTorch tensors + DataLoader]
    F --> G[Pretrained BERT-base-uncased]
    G --> H[4-class classification head]
    H --> I[Fine-tuning]
    I --> J[Save model weights]
    J --> K[Reload in VS Code]
    K --> L[Test-set inference]
    L --> M[92.93% accuracy]
    M --> N[Confusion matrix + error analysis]

    classDef done fill:#0B2430,stroke:#00E5FF,color:#E8ECF7;
    class A,B,C,D,E,F,G,H,I,J,K,L,M,N done;
```

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 🔍 Findings

### Overall result

| Metric | Result |
|---|---:|
| Test examples | 7,600 |
| Test accuracy | **92.93%** |

### Confusion matrix

Rows = actual class, columns = predicted class.

| Actual \ Predicted | World | Sports | Business | Sci/Tech |
|---|---:|---:|---:|---:|
| **World** | 1,785 | 23 | 47 | 45 |
| **Sports** | 12 | 1,879 | 6 | 3 |
| **Business** | 72 | 13 | 1,663 | 152 |
| **Sci/Tech** | 36 | 9 | 119 | 1,736 |

### Per-class accuracy

| Class | Correct | Total | Accuracy |
|---|---:|---:|---:|
| World | 1,785 | 1,900 | 93.95% |
| Sports | 1,879 | 1,900 | **98.89%** |
| Business | 1,663 | 1,900 | 87.53% |
| Sci/Tech | 1,736 | 1,900 | 91.37% |

<img src="assets/chart.svg" width="100%" alt="Animated per-class accuracy chart"/>

### 🔎 Error analysis

The largest reported confusion was between **Business and Sci/Tech**:

- Business → Sci/Tech: **152**
- Sci/Tech → Business: **119**

Sports was the strongest class in the reported confusion matrix, with **1,879 / 1,900** examples classified correctly.

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 🧠 Key Decisions

<details>
<summary><strong>Why BERT tokenization?</strong></summary>

The project uses the tokenizer associated with `bert-base-uncased` rather than simple whitespace splitting. This matches the pretrained model's vocabulary and subword-tokenization behavior.

</details>

<details>
<summary><strong>Why max sequence length = 82?</strong></summary>

Token lengths were measured using the full BERT tokenizer output:

- Minimum: 15
- Maximum: 379
- Mean: 53.17
- Median: 51
- 95th percentile: 82

The project therefore used **82** as the padding/truncation length.

</details>

<details>
<summary><strong>Why zero-based labels?</strong></summary>

The original labels were `1–4`. They were converted to `0–3` because PyTorch's `CrossEntropyLoss` expects integer class indices for the four-class classifier.

</details>

<details>
<summary><strong>Why save and reload the model?</strong></summary>

After fine-tuning, the trained BERT weights were saved and later reloaded in VS Code. This avoids repeating the training process whenever the runtime or computer is restarted.

</details>

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## ✅ Progress and Roadmap

- [x] Load and inspect AG News
- [x] Combine title + description
- [x] Analyze BERT token lengths
- [x] Tokenize with `bert-base-uncased`
- [x] Pad and truncate to 82 tokens
- [x] Build PyTorch tensors and DataLoaders
- [x] Fine-tune BERT for 4-class classification
- [x] Save trained model
- [x] Reload trained model in VS Code
- [x] Run inference on the full test set
- [x] Achieve **92.93% test accuracy**
- [x] Generate confusion matrix
- [x] Perform basic error analysis
- [x] Mark project complete

> **Status:** Project complete.

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Kartikshard/BERT_News_Classification.git
cd /BERT_News_Classification.git
```

### 2. Install dependencies

```bash
pip install torch transformers datasets accelerate scikit-learn
```

### 3. Load the saved model

```python
import torch
from transformers import AutoModelForSequenceClassification, AutoTokenizer

model_path = "./ag_news_bert"

tokenizer = AutoTokenizer.from_pretrained(model_path)

model = AutoModelForSequenceClassification.from_pretrained(
    model_path
)

model.eval()
```

### 4. Run a prediction

```python
text = "Apple announces a new technology product"

inputs = tokenizer(
    text,
    return_tensors="pt",
    truncation=True,
    padding=True
)

with torch.no_grad():
    outputs = model(**inputs)

prediction = torch.argmax(outputs.logits, dim=1)

labels = dict(
    World=0,
    Sports=1,
    Business=2,
    SciTech=3
)

label_names = {
    0: "World",
    1: "Sports",
    2: "Business",
    3: "Sci/Tech"
}

print(label_names[prediction.item()])
```

Expected prediction for the tested example:

```text
Sci/Tech
```

<img src="assets/divider.svg" width="100%" alt="animated divider"/>

<div align="center">

### Built as a hands-on Transformer learning project

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,50:FF4FD8,100:FFE66D&height=110&section=footer" width="100%" alt="footer wave"/>
</p>
