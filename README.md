Fine-Tuning Llama 3.2 for Accurate JSON-Based Data Extraction
Overview

This repository presents a complete approach to fine-tuning the Llama 3.2 language model for extracting business-related data (such as Invoices and Purchase Orders) into well-structured JSON formats.
It includes datasets, configurations, evaluation results, and detailed analysis used during the process.

Project Structure
/schema/ → Contains markdown files that define the JSON structure for invoices and purchase orders.
/data/ → Includes 80 carefully selected training samples (curated_train.jsonl) along with a curation log (curation_log.md).
/screenshots/ → Stores visual representations of structural metrics and configurations.
/eval/ → Contains raw model outputs and CSV files tracking performance for both the base Llama 3.2 model and the fine-tuned version. Also includes a failures/ folder for error analysis.
/prompts/ → Holds different prompt versions used during experimentation.
report.md → Final report comparing fine-tuning results with prompt engineering techniques.
training_config.md → Details of LoRA training parameters used in fine-tuning.
Quick Start

The dataset demonstrates how exact-match tuning improves structured output generation. The baseline model showed difficulties, especially with maintaining proper formatting boundaries.
For a deeper understanding of results and comparisons, refer to the report.md.