# Limitations and Roadmap

## Implemented

- Qwen LoRA training (script/notebook), with a normalized 49-example JSONL file and dependency-free validator;
- Version-pinned legacy SFT → DPO and alternative ORPO examples;
- Saves PEFT adapters and tokenizer metadata;
- Offline example-data checks and basic GPU preflight.

## Not implemented

Pretraining from scratch, PPO, distributed DDP/FSDP training, a model serving endpoint, completion-only masking in the Qwen path, evaluation dashboards, automated checkpoint resume, CI GPU tests, production data lineage and audit controls. Pre-training will be introduced in the next iteration.

## Suggested enhancements (proposals, not current behavior)

1. Add held-out validation and reproducible evaluation datasets.
2. Add a Qwen completion-only SFT collator and compare with all-token loss.
3. Consolidate both workflows onto one maintained TRL stack once migration is tested.
4. Add adapter reload/inference scripts, model cards, license review and benchmark reporting.
5. Add GPU CI smoke tests, dataset provenance and reproducibility manifests.
