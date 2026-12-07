---
license: cc-by-4.0
language:
- en
pretty_name: AI Case Studies Sample (Context Windows)
size_categories:
- n<1K
task_categories:
- text-classification
- tabular-classification
tags:
- enterprise-ai
- ai-adoption
- case-studies
- business
- agents
configs:
- config_name: default
  data_files: case-studies.csv
---

# AI case studies: a sample of 200 from Context Windows

200 documented case studies of companies using AI, each with the result the company reports: what they did,
the vendor they chose, whether they bought or built it, how much the AI does on its own, and a link to the full case
study. Drawn on 2026-12-07 from the 3,339 case studies on [Context Windows](https://www.contextwindows.ai),
across all 37 use cases and 22 industries.

Free to reuse with credit (CC BY 4.0). The full database, updated every day, is at
[contextwindows.ai](https://www.contextwindows.ai/case-studies).

The same files are on [GitHub](https://github.com/contextwindows/ai-case-studies-sample) and
[Hugging Face](https://huggingface.co/datasets/contextwindows/ai-case-studies-sample).

## Files

| File | What |
|---|---|
| `case-studies.csv` | The 200 rows, one per case study |
| `case-studies.json` | The same rows as JSON |

## Fields

| Field | What it holds |
|---|---|
| `company` | The company that uses the AI |
| `industry` | Its industry |
| `company_size` | large, medium-sized or small, where known |
| `region` | Where the company is |
| `use_case` | What the AI is used for, one of 37 ([definitions](https://www.contextwindows.ai/definitions)) |
| `what_they_did` | The case study in a few words |
| `key_result` | The result the company reports, in its own terms |
| `result_types` | The kinds of measured result: time saved, cost savings, revenue, profit or ROI, operational |
| `build_or_buy` | bought (a ready-made product) or built (their own), where known |
| `vendor` | The AI vendor named, where one is |
| `agentic_level`, `agentic_level_name` | How much the AI does on its own, 1 (Tool) to 5 (Agent) ([definitions](https://www.contextwindows.ai/definitions#agentic-level)) |
| `published` | When the case study was published |
| `source` | Who published it |
| `url` | The case study on Context Windows |

## How the sample was drawn

From the case studies on the site (those where the company is not itself a vendor of that kind of AI), in proportion
to the size of each use case with at least two each, the newest of each with a stated result. One row per case
study; 196 companies.

These are case studies companies and vendors chose to publish: they show what works for the companies that publish,
not every company using AI.

## Credit

Context Windows, AI case studies sample, 2026-12. https://www.contextwindows.ai

```bibtex
@misc{contextwindows_ai_case_studies_sample,
  title  = {AI case studies: a sample of 200 from Context Windows},
  author = {Context Windows},
  year   = {2026},
  url    = {https://www.contextwindows.ai},
  note   = {CC BY 4.0}
}
```
