# Deep Learning Practice

A personal repository for my deep learning learnings, paper implementations, and model training experiments.

## Contents

| Notebook / File | Topic | Description |
| :--- | :--- | :--- |
| [NLP/Pretraining_GPT.ipynb](./NLP/Pretraining_GPT.ipynb) | Language Modeling / Transformers | Pretraining a GPT-2 model from scratch using Hugging Face `transformers`, `datasets`, and `Trainer` on `bookcorpus_small_compact_512`. |
| [NLP/Tokenizer.ipynb](./NLP/Tokenizer.ipynb) | Tokenization | Training a custom BPE tokenizer from scratch using Hugging Face `tokenizers` on `bookcorpus_small_compact_512`. |
| [NLP/Continual_Pretraining.ipynb](./NLP/Continual_Pretraining.ipynb) | Continual Pretraining / LoRA | Continual pretraining of a Llama model on a Hindi dataset using LoRA (`peft`), Hugging Face `transformers`, `datasets`, and `Trainer`. |
| [NLP/Task_Specific_Finetuning.ipynb](./NLP/Task_Specific_Finetuning.ipynb) | Fine-Tuning / Classification | Task-specific fine-tuning of a Llama model for sentiment classification using Hugging Face `transformers`, `datasets`, and `Trainer`. |

## Tech Stack

- **Frameworks:** PyTorch, Hugging Face (`transformers`, `datasets`, `tokenizers`, `peft`)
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