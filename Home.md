# Pre-Training and Fine-Tuning — Engineering Wiki

This Wiki documents the actual code in this repository: Qwen2.5-0.5B-Instruct LoRA fine-tuning, a separate pinned legacy SmolLM SFT → DPO workflow, and standalone ORPO. The project name is historical: **there is no base-model pre-training loop here**, no PPO, and no end-to-end production LLM service. **Pre-training will be introduced in the next iteration with our own self-hosted or GPT-style small LLM that fits into consumer GPUs**.

## Start here

- [High-Level Design](High-Level-Design) · [Low-Level Design](Low-Level-Design) · [Mermaid Diagram Index](Architecture-Diagrams)
- [Repository Map](Repository-Structure) · [Installation](Installation) · [Quick Start](Quick-Start)
- [Qwen LoRA](Qwen-LoRA) · [SFT to DPO](SFT-to-DPO) · [ORPO](ORPO)
- [Datasets & Validation](Datasets-and-Validation) · [Data Contracts](Data-Contracts)
- [Training & Artifacts](Training-and-Checkpoints) · [Configuration](Configuration)
- [Testing](Testing) · [Troubleshooting](Troubleshooting) · [Security and Licenses](Security-and-Licensing)
- [Comparison](Workflow-Comparison) · [Publishing to GitHub](Publishing-to-GitHub) · [Limitations](Limitations-and-Next-Steps)

## System context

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

All Mermaid diagrams are embedded in Wiki Markdown and also available as editable `.mmd` files in the main repository's `diagrams/` folder.
