# GPT-2 Tokenization and Model Inference using Hugging Face Transformers

## 📌 Project Overview

This project demonstrates how to use the **GPT-2** language model from the Hugging Face Transformers library. It covers the basic workflow of:

- Loading a pre-trained GPT-2 model
- Loading the GPT-2 tokenizer
- Tokenizing user input
- Displaying input IDs and attention masks
- Converting token IDs back to tokens
- Running the model
- Viewing model outputs and logits

This project is useful for beginners who want to understand how transformer-based language models process text before fine-tuning or text generation.

---

## 📂 Technologies Used

- Python 3.x
- Hugging Face Transformers
- PyTorch

---

## 📦 Required Libraries

Install the required packages:

```bash
pip install transformers torch
```

---

## 📁 Project Structure

```
project/
│
├── gpt2_demo.py
└── README.md
```

---

## 🚀 Workflow

### Step 1: Import Libraries

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
```

---

### Step 2: Load GPT-2 Model

```python
model = AutoModelForCausalLM.from_pretrained("gpt2")
tokenizer = AutoTokenizer.from_pretrained("gpt2")
```

Downloads the pre-trained GPT-2 model and tokenizer from Hugging Face.

---

### Step 3: User Input

```python
text = "What is the Capital of France?"
```

The input sentence is provided for tokenization and inference.

---

### Step 4: Tokenization

```python
inputs = tokenizer(text, return_tensors="pt")
```

This converts the input text into tensors containing:

- Input IDs
- Attention Mask

---

### Step 5: Display Tokens

```python
print(tokenizer.tokenize(text))
```

Example Output:

```
['What', 'Ġis', 'Ġthe', 'ĠCapital', 'Ġof', 'ĠFrance', '?']
```

---

### Step 6: Display Input IDs

```python
print(inputs["input_ids"])
```

These are the numerical representations of each token.

---

### Step 7: Attention Mask

```python
print(inputs["attention_mask"])
```

The attention mask tells the model which tokens should be attended to.

---

### Step 8: Convert IDs Back to Tokens

```python
tokens = tokenizer.convert_ids_to_tokens(inputs["
