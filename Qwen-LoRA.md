# Qwen2.5 LoRA Fine-Tuning

**Source:** `qwen_alien_romulus_finetune.py` exported from the self-contained Qwen notebook, plus unchanged original `qwen_alien_romulus_finetune_fixed.py`.

**Base checkpoint:** `Qwen/Qwen2.5-0.5B-Instruct` (pretrained). **Training set:** 49 normalized `instruction`/`output` pairs on *Alien: Romulus*.

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as Qwen main()
    participant Validator as validate_jsonl()
    participant Datasets as datasets.load_dataset()
    participant HF as HF tokenizer + model
    participant PEFT as get_peft_model()
    participant Trainer as Trainer
    User->>CLI: --validate-data OR training args
    CLI->>Validator: Check schema & record count
    Validator-->>CLI: 49 records
    alt validate-data
      CLI-->>User: Exit without downloading weights
    else training
      CLI->>Datasets: Load normalized JSONL
      CLI->>HF: from_pretrained tokenizer, model
      CLI->>Datasets: chat template + tokenization
      CLI->>PEFT: LoRA q_proj/v_proj (default)
      PEFT-->>CLI: adapted model
      CLI->>Trainer: train(dataset, model, collator)
      Trainer->>Trainer: forward + backward + optimizer
      Trainer-->>CLI: training metrics
      CLI->>Trainer: save adapter, tokenizer, metrics
      CLI-->>User: Output folder
    end
```

- `apply_chat_template()` formats a user and assistant message.
- Tokenization truncates to 256 tokens by default; a data collator pads batches dynamically.
- PEFT LoRA rank **8**, alpha **16**, dropout **0.05**, targeting `q_proj` and `v_proj`.
- Default batch size 1, gradient accumulation 4, epochs 5, optimizer managed by `Trainer`, LR 2e-4.
- Causal language-model loss covers **prompt and completion**, not completion-only.
- No held-out validation set or benchmark metrics are implemented.
- Output is a PEFT **adapter**, not a self-contained full model.

See [Configuration](Configuration), [Training & Artifacts](Training-and-Checkpoints), and [Data Contracts](Data-Contracts).
