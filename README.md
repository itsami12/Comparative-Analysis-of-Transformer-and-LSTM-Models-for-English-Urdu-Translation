# Comparative Analysis of Neural Machine Translation Models for English–Urdu Translation

This repository contains the implementation and experimental analysis of multiple **Neural Machine Translation (NMT)** architectures for **English-to-Urdu translation**.  
The project compares classical and modern deep learning approaches to understand architectural trade-offs for **low-resource language pairs**.

---

## 📄 Research Paper

The full methodology, experiments, and results are documented in the research paper:

📘 **Comparative Analysis of Neural Machine Translation Architectures for English–Urdu Translation**  

📄 **Paper:** [Download PDF](question1.pdf)

---

## 🎯 Objectives

This research aims to:

- Implement and compare multiple NMT architectures
- Analyze the impact of attention mechanisms on Urdu translation
- Evaluate performance across quality, efficiency, and resource usage
- Study the benefits of transfer learning for low-resource languages

---

## 🧠 Models Implemented

The following models are implemented and evaluated:

### 1. Custom Transformer (From Scratch)
- Multi-head self-attention
- Positional encoding
- Encoder–decoder architecture
- Optimized using Noam learning rate schedule

### 2. LSTM Sequence-to-Sequence Model
- Bidirectional LSTM encoder
- Attention-based decoder
- Teacher forcing during training

### 3. Pretrained MarianMT Model
- Helsinki-NLP `opus-mt-en-ur`
- Fine-tuned on English–Urdu parallel corpus
- Demonstrates transfer learning benefits

---

## 📊 Dataset

- **Language Pair:** English → Urdu  
- **Corpus Size:**
  - Training: ~31,000 sentence pairs
  - Testing: ~7,800 sentence pairs
- **Domain:** Biblical text
- **Max Sequence Length:** 100 tokens

Preprocessing steps include:
- Text normalization
- Tokenization
- Padding and truncation
- Special token handling (BOS, EOS, PAD)

---

## ⚙️ Training Strategy

- Optimizer: Adam / AdamW
- Loss: Cross-Entropy (padding ignored)
- Gradient clipping
- Early stopping
- **5-fold cross-validation** for hyperparameter tuning

---

## 📈 Evaluation Metrics

Models are evaluated using:

- BLEU score
- ROUGE-1, ROUGE-2, ROUGE-L
- Perplexity
- Token-level accuracy
- Inference speed
- Memory usage

---

## 🏆 Key Results

| Model | BLEU | Accuracy (%) | Inference Speed (ms) |
|-----|------|-------------|---------------------|
| LSTM Seq2Seq | 23.18 | 63.71 | 38.7 |
| Custom Transformer | 28.45 | 68.34 | 42.3 |
| Pretrained MarianMT | **35.62** | **72.15** | **35.2** |

**Key Findings:**
- Pretrained MarianMT significantly outperforms custom models
- Attention mechanisms improve translation fluency
- Transformer balances performance and efficiency
- Transfer learning is crucial for low-resource languages like Urdu

---

## 📓 Code and Notebooks

- `gen-assignmnt-3-part-1.ipynb`
  - Data preprocessing
  - Model implementation
  - Training and evaluation

---

## 🛠️ Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- MarianMT
- SacreBLEU
- NumPy
- Matplotlib

---

## 🚀 Applications

- English–Urdu machine translation
- Low-resource language research
- Comparative deep learning studies
- NLP education and experimentation

---

## ⚠️ Limitations

- Limited dataset size
- Domain-specific corpus
- Automatic metrics may not capture all linguistic nuances

---

## 🔮 Future Work

- Data augmentation via back-translation
- Multilingual transfer learning (Hindi, Punjabi)
- Human evaluation studies
- Domain adaptation
- Model compression for deployment

---

## 📄 Citation

If you use this work, please cite:

**Comparative Analysis of Neural Machine Translation Architectures for English–Urdu Translation**  
Sami Naeem  
FAST–NUCES Islamabad

---

## 📜 License

This project is intended for **academic and educational use only**.

---

## 🤝 Acknowledgements

- FAST–NUCES Islamabad
- Hugging Face Transformers
- PyTorch community
- SacreBLEU authors
