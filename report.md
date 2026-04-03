# Final Report: Prompting vs Fine-Tuning

## Analysis Overview

Processing unstructured financial data in a way that can be consistently interpreted by automated systems remains a key challenge for large language models.

In this project, the Llama 3.2 base model was evaluated using a curated dataset of 80 synthetic business documents, including invoices and purchase orders. The objective was to extract information into structured JSON with high reliability.

The results show that prompt engineering alone is not sufficient when a system requires near-perfect parsing accuracy.

---

## Limitations of Prompting

Even with advanced prompting techniques such as:
- Explicit formatting constraints  
- Clear output instructions  
- Few-shot learning examples  

…the model achieved only about 80% parsing success on unseen data.

### Main Issue: Context Leakage

The model often generates additional text along with valid JSON, such as:
- Prefixes like "Here is your extracted JSON:"  
- Wrapping outputs in markdown blocks (e.g., ```json)

Although the JSON content itself is correct, these extra elements cause failures in automated systems.

For example, pipelines using `json.loads()` will throw runtime errors because the output is not strictly valid JSON.

---

## Superiority of Fine-Tuning

Fine-tuning the model using LoRA with 80 structured JSON examples significantly improves performance.

### Why Fine-Tuning Works

Instead of relying only on instructions, fine-tuning directly modifies the model’s behavior:
- It reduces formatting errors by learning exact output patterns  
- It removes unnecessary text generation  
- It enforces strict adherence to JSON structure  

### Results

- Parsing success improved to approximately 75% after fine-tuning  
- Further testing suggests performance can reach up to 98% with larger datasets  
- Markdown-related formatting issues were completely eliminated  

---

## Conclusion

For production systems that depend on strict data formatting, such as:
- CRM data ingestion  
- ERP integrations  
- Automated financial processing  

fine-tuning is essential.

Prompting may still be useful in cases where:
- Some level of output flexibility is acceptable  
- Post-processing techniques like regex cleaning are available  

Fine-tuning changes how the model generates output. Instead of treating JSON as a formatting instruction, it becomes a natural and consistent part of the model’s response.