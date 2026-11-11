# Legacy SFT → DPO

**Source:** `LLM_Training_Fixed_v2.py`. This example pins Transformers 4.40.0, TRL 0.8.6, PEFT 0.10.0, datasets 2.18.0, accelerate 0.29.0. Default base checkpoint is `HuggingFaceTB/SmolLM-135M`.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as Legacy main()
    participant Preflight as load_dependencies()
    participant Model as make_model()
    participant SFT as SFTTrainer
    participant DPO as DPOTrainer
    User->>CLI: --mode sft-dpo
    CLI->>Preflight: Assert exact legacy versions
    CLI->>Model: Load SmolLM, tokenizer, LoRA
    CLI->>SFT: Build 6-example completion-only dataset
    SFT->>SFT: train()
    SFT-->>CLI: save SFT adapter
    CLI->>Model: load_adapter(sft_reference, frozen)
    CLI->>DPO: Build 5 chosen/rejected pairs
    Note over DPO,Model: Train default adapter vs frozen SFT reference
    DPO->>DPO: train(beta=0.1)
    DPO-->>CLI: save DPO adapter
    CLI-->>User: Adapters and sample generations
```

## Data and loss behavior

- SFT: six example instruction/completion strings; the `Instruct: … Output:` marker allows completion-only response masking.
- SFT adapter saved to `llm_training_output/sft_adapter/`.
- DPO: five preference tuples stored as `prompt`, `chosen`, and `rejected`.
- The SFT adapter is also loaded under `sft_reference` with trainable gradients disabled; the active adapter is compared against this reference in DPO.
- DPO `beta=0.1`; output adapter at `llm_training_output/dpo_adapter/`.
- Three sample generations are printed for qualitative inspection, but **no controlled evaluation** is implemented.

Do not merge the Qwen modern requirements with the legacy requirements.
