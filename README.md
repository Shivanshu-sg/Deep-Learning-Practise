# Deep Learning Practice

A personal repository for my deep learning learnings, paper implementations, and model training experiments.

## Contents

| Notebook / File | Topic | Description |
| :--- | :--- | :--- |
| [Pretraining_GPT.ipynb](./Pretraining_GPT.ipynb) | Language Modeling / Transformers | Pretraining a GPT-2 model from scratch using Hugging Face `transformers`, `datasets`, and `Trainer` on `bookcorpus_small_compact_512`. |
| [Tokenizer.ipynb](./Tokenizer.ipynb) | Tokenization | Training a custom BPE tokenizer from scratch using Hugging Face `tokenizers` on `bookcorpus_small_compact_512`. |

## Tech Stack

- **Frameworks:** PyTorch, Hugging Face (`transformers`, `datasets`)
- **Experiment Tracking:** Weights & Biases (`wandb`)
- **Data & Visualization:** NumPy, Pandas, Matplotlib

## Getting Started

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd "Deep Learning Practice"
   ```
2. Install dependencies as needed for each notebook (e.g., `torch`, `transformers`, `datasets`, `wandb`).
3. Open any `.ipynb` file in Jupyter, VS Code, or Google Colab to explore and run the experiments.