# Mermaid Architecture Diagrams

GitHub renders the Mermaid blocks below in Wiki Markdown. Download editable `.mmd` sources from the main repository’s `diagrams` directory.

## 01 System Context

```mermaid
flowchart LR
    Dev["Developer / Researcher"] --> CLI["PowerShell CLI / Jupyter notebook"]
    CLI --> Q["Qwen LoRA workflow"]
    CLI --> P["Legacy TRL workflow"]
    D["49 Q&A examples · JSONL"] --> Q
    S["6 SFT examples · embedded"] --> P
    R["5 preference pairs · embedded"] --> P
    HF[("Hugging Face model hub")] --> Q
    HF --> P
    Q --> QA["LoRA adapter + tokenizer + training metrics"]
    P --> PA["SFT / DPO / ORPO adapters"]
```

## 02 High Level Architecture

```mermaid
flowchart TB
    subgraph Setup["Project execution"]
      CLI["CLI or Jupyter"] --> Branch{"Selected workflow"}
    end
    subgraph Modern["Qwen modern environment · Transformers 5.x"]
      File["data/alien_romulus_qa.jsonl"] --> Validate["validate_jsonl()"]
      Validate --> HFData["datasets.load_dataset()"]
      HFData --> Chat["Qwen chat template"]
      Chat --> Tokens["Tokenizer + causal LM collator"]
      Qwen["Qwen2.5-0.5B-Instruct pretrained weights"] --> LoRA["PEFT LoRA on q_proj, v_proj"]
      Tokens --> Trainer["Transformers Trainer"]
      LoRA --> Trainer
      Trainer --> Adapter["Saved Qwen LoRA adapter"]
    end
    subgraph Legacy["Legacy environment · TRL 0.8.6"]
      Pairs["6 SFT + 5 preference examples"] --> LegacyTrain["Legacy training pipeline"]
      Smol["SmolLM-135M base model"] --> LegacyTrain
      LegacyTrain --> Decision{"Training mode"}
      Decision -->|sft-dpo| SFT["Completion-only SFT"]
      SFT --> DPO["DPO vs frozen SFT adapter"]
      Decision -->|orpo| ORPO["Standalone ORPO"]
      DPO --> SaveD["SFT & DPO adapters"]
      ORPO --> SaveO["ORPO adapter"]
    end
    Branch -->|Qwen LoRA| Validate
    Branch -->|Legacy TRL| LegacyTrain
```

## 03 Low Level Components

```mermaid
classDiagram
    class QwenCLI {
        +build_parser() ArgumentParser
        +validate_jsonl(path) int
        +main(argv) None
    }
    class LegacyCLI {
        +validate_data() None
        +load_dependencies(mode) dict
        +check_hardware(args, torch) tuple
        +make_model(args, deps, cuda) tuple
        +build_sft_dataset(Dataset, eos) Dataset
        +build_preference_dataset(Dataset, eos) Dataset
        +run_sft_dpo(args, deps, tokenizer, model, fp16, bf16) None
        +run_orpo(args, deps, tokenizer, model, fp16, bf16) None
        +main(argv) None
    }
    class Trainer {
        +train()
        +save_model(path)
    }
    class SFTTrainer {
        +train()
        +save_model(path)
    }
    class DPOTrainer {
        +train()
    }
    class ORPOTrainer {
        +train()
    }
    class PEFTModel {
        +load_adapter(path, adapter_name)
        +set_adapter(name)
    }
    QwenCLI ..> Trainer : configures
    QwenCLI ..> PEFTModel : applies LoRA
    LegacyCLI ..> SFTTrainer : mode sft-dpo
    LegacyCLI ..> DPOTrainer : mode sft-dpo
    LegacyCLI ..> ORPOTrainer : mode orpo
    LegacyCLI ..> PEFTModel : adapter handling
```

## 04 Qwen Training Sequence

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

## 05 SFT DPO Sequence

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

## 06 ORPO Alternative

```mermaid
flowchart TD
    Start["Fresh legacy execution"] --> Mode["--mode orpo"]
    Mode --> Check["Pinned stack and CUDA checks"]
    Check --> Model["SmolLM + LoRA adapter"]
    Model --> Data["5 chosen/rejected preference pairs"]
    Data --> Trainer["ORPOTrainer: likelihood + odds-ratio term"]
    Trainer --> Output["orpo_adapter + tokenizer"]
    Separate["NOT run after SFT → DPO"] -.-> Mode
```

## 07 LoRA Internals

```mermaid
flowchart TD
    X["Hidden states X"] --> Projection["Attention projection q_proj/v_proj"]
    W["Frozen base weights W"] --> Projection
    A["Trainable low-rank matrix A"] --> Delta["Low-rank update ΔW = B·A"]
    B["Trainable low-rank matrix B"] --> Delta
    Delta --> Projection
    Projection --> Attention["Attention computation within pretrained causal LM"]
    Attention --> Loss["Causal LM loss over unmasked tokens"]
    Loss --> Optim["Update LoRA A/B only"]
```

## 08 Data Lineage

```mermaid
flowchart LR
    Uploaded["Uploaded data.zip"] --> Pretty["Pretty-printed 49 JSON objects"]
    Pretty --> Normalize["One JSON object per line"]
    Normalize --> Clean["data/alien_romulus_qa.jsonl"]
    Clean --> Validate["validate_jsonl(): 49 valid pairs"]
    Validate --> Chat["Chat template user + assistant"]
    Chat --> Tokenize["Tokenizer IDs"]
    Tokenize --> Train["Qwen Trainer"]
    Uploaded --> Unused["Smartphone / Wikipedia / space corpora: not used"]
```

## 09 Artifact Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Validate
    Validate --> Training : dependencies and model available
    Validate --> [*] : validate-data mode
    Training --> QwenAdapter : Qwen LoRA
    Training --> SFTAdapter : legacy SFT
    SFTAdapter --> DPOAdapter : reference frozen
    Training --> ORPOAdapter : separate legacy run
    QwenAdapter --> [*]
    DPOAdapter --> [*]
    ORPOAdapter --> [*]
```

## 10 Trust and Dependencies

```mermaid
flowchart TB
    Local["Local project and datasets"] --> Python["Isolated virtual environment"]
    Hub[("External Hugging Face model hub")] --> Python
    Python --> Disk["Local adapter outputs"]
    User["Developer-supplied credentials (if needed)"] -.-> Hub
    Python --> Boundary["No production API / no inference service"]
    Zip["Bundled data.zip with unverified provenance"] -. "Review before publishing" .-> Local
```
