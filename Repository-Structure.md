# Repository Map

```text
Pre-training-and-Fine-tuning/
├── README.md
├── qwen_alien_romulus_finetune_fixed.py  # Qwen LoRA CLI and offline data validation
├── qwen_Alien_Romulus_Fine_Tuning.ipynb # Qwen notebook
├── LLM_Training_Fixed_v2.py             # Legacy SFT/DPO/ORPO
├── LLM_Training_Fixed_v2.ipynb
├── requirements.txt
├── requirements_legacy_llm_v2.txt
├── data/alien_romulus_qa.jsonl
├── data.zip
└── docs/                               # GitHub Pages source
```

The Qwen workflow reads the normalized JSONL file. The legacy workflow uses examples embedded in its script. See [[Datasets and Validation|Datasets-and-Validation]] for the data layout and [[Publishing to GitHub|Publishing-to-GitHub]] for editing this Wiki.
