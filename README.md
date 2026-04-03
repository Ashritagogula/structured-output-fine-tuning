# Structured Output Fine-Tuning: Train Llama 3.2 for Reliable JSON Extraction

## Overview
This repository contains the full methodology, datasets, evaluation logs, schemas, and analytical reports demonstrating how to fine-tune the Llama 3.2 LLM to reliably extract business data (Invoices and Purchase Orders) into structured JSON formats.

## Structure
* **/schema/**: Markdown definitions for JSON structure (Invoices and POs).
* **/data/**: The 80 curated training examples (`curated_train.jsonl`) and curation event log (`curation_log.md`).
* **/screenshots/**: Structural metrics and visual configurations.
* **/eval/**: Verbatim responses and CSV success tracking for both the Baseline Llama 3.2 and the Fine-Tuned Llama 3.2. Includes the failure analysis subset under `failures/`.
* **/prompts/**: Prompt iteration experimentation formats.
* **report.md**: The final analysis comparing fine-tuning strictly against prompt-engineering.
* **training_config.md**: Exact LoRA hyperparameters.

## Quick Start
The dataset files highlight the effectiveness of exact match tuning. Baseline metrics heavily struggled with markdown boundaries. Review the `report.md` for the conclusive findings on structural extraction mapping.
