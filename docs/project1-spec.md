# Problem

Recognizing customer intent during a conversation is an important factor in customer service departments to understand people's struggles and find opportunities. This project aims to create a small LM-powered app that can recognize the intent from online banking queries

# Input and output schema

Input schema for model dev: Pairs (query, label)
Input in prod: query
Output (name:type): {summary: str, category: str } 
Allowed category values are one of the 77 intents. 

# Success criteria

- Category accuracy
- Valid-JSON rate (>=99%)
- Invalid category rate
- Macro-F1
- Comparison against a TF-IDF plus logistic regression classifier
- Everything evaluated on 500 test samples


# Data

Dataset: banking77 dataset available in huggingface: https://huggingface.co/datasets/PolyAI/banking77
Licence: Creative Commons Attribution 4.0 International
Sample: 1000 as a dev set and 500 for evaluation taken randomly from the original dataset. Stratified sampling with fixed seed.

# Constraints

This projects runs on a free databricks instance which comes with a limited computing capacity in both size and usage.
Free tier does not have access to GPU acceleration. 