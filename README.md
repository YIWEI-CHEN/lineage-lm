# Lineage-LM

**From Enterprise Pipelines to Agent Context: Distilling Compact Models for Schema Lineage**<br>
Yi-Wei Chen, Jiaqi Yin, Meng-Lung Lee, Xiya Liu. AABA4ET workshop @ NeurIPS 2026 (Sydney).

[![arXiv](https://img.shields.io/badge/arXiv-2612.00941-b31b1b.svg)](https://arxiv.org/abs/2612.00941)
[![NeurIPS](https://img.shields.io/badge/NeurIPS_2026-AABA4ET_poster-4b5660.svg)](https://neurips.cc/virtual/2026/loc/sydney/160052)
[![Project page](https://img.shields.io/badge/Project-page-20282f.svg)](https://yiwei-chen.github.io/lineage-lm/)
![Model](https://img.shields.io/badge/%F0%9F%A4%97_Model-coming_soon-ffcc4d.svg)

## TL;DR

A **7B model**, distilled from GPT-4.1 traces and tuned with a new **Graded SLiCE** reward,
extracts schema lineage from enterprise pipeline code at **GPT-4o level**, and that lineage
nearly **triples** a text-to-SQL agent's accuracy.

## Model

The model checkpoint is coming soon on Hugging Face. It is Qwen2.5-Coder-7B fine-tuned with
SFT and GRPO, with the LoRA adapter merged into the base weights (BF16), so it loads directly
with `transformers`. Given a pipeline script and one target column, it returns the column's
source columns, source tables, transformations, and aggregations. The model card will describe
the prompt format and include a usage example.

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

## Contact

Questions or feedback? [Open an issue](https://github.com/YIWEI-CHEN/lineage-lm/issues).
