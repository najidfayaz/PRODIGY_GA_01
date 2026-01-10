# PRODIGY_GA_01
Text Generation with GPT-2

Task Overview
This project is part of the Generative AI Internship at Prodigy Infotech.  
The objective of this task is to fine-tune a pre-trained GPT-2 model on a custom text dataset and generate coherent, contextually relevant text based on a given prompt.

---

Model Used
- GPT-2 (Transformer-based language model by OpenAI)
- Implemented using Hugging Face Transformers

---

Dataset
A small custom dataset containing beginner-friendly explanations of Artificial Intelligence and related concepts was created manually for training.

File:
- `train.txt`

---

Implementation Details
- Tokenization using GPT-2 tokenizer
- Labels explicitly set for language modeling
- Model fine-tuned for 2 epochs
- Text generation performed using a custom prompt

The entire implementation was executed using Google Colab for stable environment and internet access.

---

How to Run
1. Open the notebook `GPT2_Text_Generation_Prodigy.ipynb` in Google Colab
2. Run all cells sequentially
3. The generated text will be displayed and saved in `output.txt`

---

Output
- Generated text is stored in `output.txt`
- Fine-tuned model is saved in `trained_model/`

---

Result
The fine-tuned GPT-2 model successfully generates meaningful and context-aware text aligned with the training data style.

---

Author
Najid Fayaz  
Generative AI Intern – Prodigy Infotech
