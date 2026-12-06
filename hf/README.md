---
license: apache-2.0
base_model: Qwen/Qwen2.5-Coder-7B
base_model_relation: finetune
library_name: transformers
pipeline_tag: text-generation
language:
- en
tags:
- schema-lineage
- data-lineage
- code
- grpo
- distillation
---

# lineage-lm-7B

A 7B model that reads an enterprise data-pipeline script (SQL, PySpark, Scala, ...)
and returns the **target-specific schema lineage** of one output column: its
source columns, ultimate source tables, transformation chain, and aggregations.
It provides lineage context for data and coding agents (e.g. text-to-SQL), and
runs locally when code cannot leave the organization.

It accompanies the paper *From Enterprise Pipelines to Agent Context: Distilling
Compact Models for Schema Lineage* (AABA4ET workshop, NeurIPS 2026).

- Code: https://github.com/YIWEI-CHEN/lineage-lm
- Paper: https://arxiv.org/abs/2612.00941

## Training

| Stage | What |
|---|---|
| Base | [Qwen/Qwen2.5-Coder-7B](https://huggingface.co/Qwen/Qwen2.5-Coder-7B), revision `c635280e` |
| Distillation | GPT-4.1 turns expert lineage annotations into reasoning traces; only traces whose answer scores > 0.95 under SLiCE are kept |
| SFT | LoRA (r = 16, alpha = 32, dropout 0.05, all linear layers), completion-only, BF16 |
| RFT | GRPO with the **Graded SLiCE** reward (hard format/validity gates + component-level partial credit), continuing the SFT adapter |
| Release | the final LoRA adapter merged into the base weights (BF16) |

Training used 28 pipelines from a proprietary enterprise benchmark; that data is
**not** released.

## Results

Evaluated on 7 pipelines unseen during training, covering 195 target columns.

| Metric | This model | Reference |
|---|---|---|
| Pipeline-macro SLiCE | **0.5843** | GPT-4o 0.5764 (same evaluator) |
| Text-to-SQL execution accuracy on lineage-dependent questions, with this model's lineage as context | **75.0%** | 27.4% with matched metadata but no lineage |

## Usage

Give the pipeline script in the system message and ask for one target column in
the user message, through the Qwen chat template. The prompt below is the abridged
form published in the paper's appendix.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "feberium/lineage-lm-7B"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype="auto", device_map="auto")

def system_prompt(pipeline_script: str) -> str:
    return f"""You are a data lineage analysis assistant. Analyze the provided data generation script and trace the lineage of the target column specified by the user.

Return exactly two sections:
1. <think> ... </think>
2. <answer> {{
    "source_schema": "...",
    "source_table": "...",
    "transformation": "...",
    "aggregation": "..."
}} </answer>

Rules:
- The answer must be a valid dictionary containing all four keys.
- ...
- Explain in <think> how every value in <answer> follows from the script.

Data Pipeline Script:
{pipeline_script}"""

# A synthetic example pipeline.
script = """
CREATE TEMP VIEW paid AS
SELECT customer_id, amount_usd * fx_rate AS amount_eur, order_date
FROM sales.orders o JOIN ref.fx_rates r ON o.currency = r.currency
WHERE status = 'PAID';

INSERT INTO mart.customer_revenue
SELECT customer_id, SUM(amount_eur) AS revenue_eur
FROM paid
GROUP BY customer_id;
"""

messages = [
    {"role": "system", "content": system_prompt(script)},
    {"role": "user", "content": "Find the schema lineage for revenue_eur in the table mart.customer_revenue"},
]
inputs = tokenizer.apply_chat_template(
    messages, add_generation_prompt=True, return_tensors="pt", return_dict=True
).to(model.device)
out = model.generate(
    **inputs, max_new_tokens=2048, do_sample=False,
    stop_strings=["</answer>"], tokenizer=tokenizer,
)
print(tokenizer.decode(out[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

The completion is `<think> ... </think>` followed by `<answer> {...} </answer>`,
where the answer is a JSON object with the four keys above. Stop generation at
`</answer>` if your serving stack supports stop strings (e.g. vLLM).

## Limitations

- Downstream gains were measured with one SQL agent on synthetic DuckDB data; results
  may not transfer to other code bases or agents.
- Many answers are partially wrong, for example a missed source table or column.
  Review outputs before relying on them.
- Long scripts: the model was trained with prompts up to about 22.8k tokens.
- Extracted lineage can encode sensitive business logic; keep appropriate access controls.

## Citation

```bibtex
@misc{chen2026lineagelm,
  title         = {From Enterprise Pipelines to Agent Context: Distilling Compact Models for Schema Lineage},
  author        = {Yi-Wei Chen and Jiaqi Yin and Meng-Lung Lee and Xiya Liu},
  year          = {2026},
  eprint        = {2612.00941},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2612.00941}
}
```
