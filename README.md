# Qwen3-Math-CoT-LoRA

This project demonstrates the fine-tuning of the **Qwen3 8B** model using **LoRA** (Low-Rank Adaptation) and **Unsloth**. The primary goal is to enhance the model's ability to solve mathematical problems with high precision by leveraging function calling and Chain of Thought (CoT) reasoning.

## 🎯 Purpose

The main objective of this fine-tuning process is to create a model that can:

1.  **Calculate Precisely**: Utilize function calling capabilities to perform accurate mathematical calculations, overcoming the limitations of standard LLM arithmetic.
2.  **Explain Results**: articulate the results returned by the function calls in a clear and understandable manner.
3.  **Think Step-by-Step**: Employ Chain of Thought (CoT) reasoning to break down complex problems and explain the solution process logically.

## 🧠 Model Information

- **Base Model**: `Qwen/Qwen3-8B-Base` (e.g., Qwen/Qwen2.5-Math-7B-Instruct)
- **Fine-tuned Model**: You can find the fine-tuned model on Hugging Face here:
  - 🔗 **https://huggingface.co/Qwen/Qwen3-8B-Base**

## 📚 Dataset

The dataset used for this project was specifically curated to improve mathematical reasoning and function calling capabilities.

- **Source**: Derived from a collection of math problem and solution pairs.
- **Generation**: The data was processed and converted into the **ChatML** format using the larger **Kimi2.5** LLM. Kimi2.5 was used to generate the necessary function call structures and step-by-step explanations to train the model effectively.
- **Dataset Link**: `https://huggingface.co/datasets/qwedsacf/competition_math`

## 🛠️ Technology Stack

- **Unsloth**: Used for efficient and faster fine-tuning of the LLM.
- **LoRA**: Applied to fine-tune the model with a smaller number of trainable parameters.
- **Qwen3 8B**: The target architecture for this project.

## 🚀 Usage

To use the fine-tuned model, you can load it using the `unsloth` library or `transformers`.

```python
from unsloth import FastLanguageModel

max_seq_length = 2048
dtype = None
load_in_4bit = True

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = "framadhita/qwen3-8B-math-CoT_LoRA",
    max_seq_length = max_seq_length,
    dtype = dtype,
    load_in_4bit = load_in_4bit,
)
FastLanguageModel.for_inference(model)

# ... inference code ...
```
