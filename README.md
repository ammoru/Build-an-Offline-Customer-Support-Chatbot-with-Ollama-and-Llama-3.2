# Offline Customer Support Chatbot with Ollama + Llama 3.2

This project builds a fully local customer support chatbot workflow for a fictional e-commerce store. It compares zero-shot and one-shot prompting using Ollama-served llama3.2:3b and logs outputs for manual evaluation.

## Project Structure

```text
.
├── prompts/
│   ├── zero_shot_template.txt
│   └── one_shot_template.txt
├── eval/
│   └── results.md
├── chatbot.py
├── setup.md
├── report.md
└── README.md
```

## What the script does

- Loads two prompt templates from prompts/.
- Iterates over 20 adapted e-commerce customer queries.
- Sends each query twice to local Ollama:
  - Zero-Shot
  - One-Shot
- Writes results into eval/results.md as a markdown table with scoring columns.

## Methodology Summary

- Dataset approach: 20 e-commerce queries adapted from technical support style intents.
- Prompting comparison: zero-shot versus one-shot using the same role and tone instructions.
- Scoring rubric: manual 1-5 scores for Relevance, Coherence, and Helpfulness.
- Evaluation unit: 40 total responses (20 queries x 2 prompting methods).

## Key Findings

- Zero-shot averages: Relevance 4.60, Coherence 4.85, Helpfulness 3.90.
- One-shot averages: Relevance 4.65, Coherence 4.90, Helpfulness 3.85.
- One-shot was slightly better for response structure and consistency.
- Zero-shot was slightly better at actionable follow-up prompts in some troubleshooting cases.
- Both methods require stronger policy grounding and backend integrations to reduce contradictory policy answers.

## Requirements

- Ollama installed and running locally
- Model pulled: llama3.2:3b
- Python 3.9+
- Python packages: requests, datasets

## Quick Start

1. Follow setup.md.
2. Run:

```powershell
python chatbot.py
```

3. Open eval/results.md and manually score each row.
4. Finalize report.md using quantitative and qualitative findings.

## Core Requirement Mapping

1. Required files and directories exist at repository root.
2. chatbot.py posts to http://localhost:11434/api/generate with model llama3.2:3b.
3. prompts/ contains distinct zero-shot and one-shot templates.
4. chatbot.py processes 20 distinct adapted e-commerce queries.
5. eval/results.md includes required table columns and both prompting methods.
6. report.md compares methods, summarizes averages, and discusses limitations.
