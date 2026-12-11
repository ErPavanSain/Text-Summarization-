# Text-Summarization-# Text Summarization using Generative AI, NLP & Transformers

## 📌 Project Overview

This project implements an AI-powered Text Summarization system using Natural Language Processing (NLP), Generative AI, and Transformer-based architecture. It uses the pretrained T5-Small model and fine-tunes it on the SAMSum dataset to generate concise and meaningful summaries from long conversations or dialogues.

The model is trained using Hugging Face Transformers and PyTorch to understand conversational context and produce human-readable summaries.

## 🎯 Objectives

- Develop an AI-based automatic text summarization system.
- Fine-tune a pretrained Transformer model for dialogue summarization.
- Apply NLP techniques for text preprocessing and tokenization.
- Generate concise summaries from lengthy conversations.
- Explore the practical applications of Generative AI and Large Language Models.

## 🛠️ Technologies Used

- Python
- Natural Language Processing (NLP)
- Generative AI
- Large Language Models (LLMs)
- Transformer Architecture
- T5-Small (Text-to-Text Transfer Transformer)
- Hugging Face Transformers
- PyTorch
- Pandas
- Jupyter Notebook
- SAMSum Dataset

## 🧠 Model Architecture

**T5-Small (Text-to-Text Transfer Transformer)**

T5 is a pretrained Transformer model that converts text-based input into text-based output. In this project, it is fine-tuned to generate summaries of dialogues.

Workflow:

1. Input dialogue
2. Text preprocessing
3. Tokenization using T5Tokenizer
4. Transformer-based text generation
5. Fine-tuning using SAMSum dataset
6. Summary generation

## 📂 Project Structure

```text
Text-Summarization-Generative-AI/
│
├── text_summarizer.ipynb
├── samsum-train.csv
├── samsum-validation.csv
├── saved_summary_model/
│   ├── config.json
│   ├── model.safetensors
│   └── tokenizer files
│
├── results/
│
├── requirements.txt
└── README.md
```

*Note: The dataset, saved model, and results directories are created or downloaded during project execution. Include them in your repository only if appropriate.*

## 📊 Dataset

**SAMSum Dataset**

The SAMSum dataset contains conversational dialogues along with human-written summaries.

In this project:
- 4,000 training samples are selected.
- 500 validation samples are selected.
- Random sampling is performed using `random_state=42`.
- Dialogues and summaries are cleaned and tokenized before model training.

## ⚙️ Key Features

- Automated text summarization
- Dialogue understanding
- NLP text preprocessing
- Transformer-based text generation
- Fine-tuning of pretrained T5 model
- Beam search-based summary generation
- Custom dialogue summarization
- Model saving and loading for future inference

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Text-Summarization-Generative-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd Text-Summarization-Generative-AI
```

### 3. Install Dependencies

```bash
pip install pandas torch transformers sentencepiece
```

### 4. Download the SAMSum Dataset

Download the SAMSum dataset and place the following files in the project directory:

- `samsum-train.csv`
- `samsum-validation.csv`

### 5. Run the Jupyter Notebook

```bash
jupyter notebook text_summarizer.ipynb
```

Execute the notebook cells sequentially to preprocess the data, fine-tune the model, and generate summaries.

## 💻 Example

### Input Dialogue

```text
Reporter: Artificial intelligence is growing rapidly across industries.
Expert: AI is helping automate tasks and improve decision-making.
Reporter: However, ethical concerns and job displacement remain challenges.
Expert: Responsible AI development is essential for the future.
```

### Generated Summary

```text
Artificial intelligence is expanding across industries,
improving automation and decision-making while raising
ethical concerns that require responsible development.
```

*The output above is an illustrative example.*

## 🔍 Applications

- Meeting and conversation summarization
- News summarization
- Customer support conversation analysis
- Educational content summarization
- Business communication summarization
- Document summarization systems

## 📈 Future Enhancements

- Develop an interactive web application using Streamlit.
- Integrate a user-friendly interface for text input.
- Support summarization of PDF and DOCX documents.
- Evaluate model performance using ROUGE scores.
- Deploy the model using Hugging Face Spaces or Streamlit Cloud.
- Improve summary quality using larger Transformer models.

## 👨‍💻 Author

**Pavan Sain**

B.Tech Computer Science & Engineering  
Aspiring AI/ML Engineer | Data Science | Generative AI | NLP

## ⭐ Acknowledgements

- Hugging Face Transformers
- SAMSum Dataset
- PyTorch
- Google Research – T5 Model

---

⭐ If you find this project useful, consider giving this repository a star!
