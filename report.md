# Report: Zero-Shot vs One-Shot Prompting for an Offline E-commerce Support Chatbot

## Introduction

This project evaluates whether a locally hosted small language model (llama3.2:3b via Ollama) is feasible for customer support in an e-commerce setting. The experiment compares zero-shot and one-shot prompting to determine whether providing a single example improves response quality.

## Methodology

- Model and runtime:
  - Ollama endpoint: http://localhost:11434/api/generate
  - Model: llama3.2:3b
- Prompting methods:
  - Zero-shot template with role, tone, and behavior instructions.
  - One-shot template with the same instructions plus one hardcoded example.
- Query set:
  - 20 adapted e-commerce support queries based on support-style intents.
- Evaluation rubric (manual scoring, 1-5):
  - Relevance: alignment with customer question.
  - Coherence: clarity and grammatical quality.
  - Helpfulness: practical next-step guidance.

## Results and Analysis

Using the scored entries in eval/results.md, the method-wise averages are:

| Metric | Zero-Shot Average | One-Shot Average |
|---|---:|---:|
| Relevance | 4.60 | 4.65 |
| Coherence | 4.85 | 4.90 |
| Helpfulness | 3.90 | 3.85 |

### Observed qualitative patterns

1. One-shot improved structure consistency in instructional queries. For example, Query 3 (order tracking) produced a cleaner, step-oriented answer in one-shot versus a slightly cut-off response in zero-shot.
2. One-shot performed better on policy-timeframe style questions in Query 10 (refund timing), where it produced a direct 5-7 business day answer while zero-shot deflected to customer support.
3. Zero-shot was sometimes more assertive and practical in issue-resolution scenarios, such as Query 9 (damaged product), where it asked for order details and evidence and offered replacement flow more directly.
4. Both methods showed occasional policy inconsistency and hallucination risk. Query 13 (size exchange) is the clearest example: zero-shot said exchanges are supported, while one-shot said they are not.
5. Several responses from both methods were truncated near the end due generation limits, which reduced helpfulness despite good relevance/coherence in earlier portions.

Overall interpretation:

- One-shot marginally outperformed zero-shot on relevance and coherence.
- Zero-shot marginally outperformed one-shot on helpfulness because it more often asked for actionable next-step details.
- The quality gap is small, suggesting prompt method alone is less important than adding policy grounding and retrieval.

## Conclusion and Limitations

Local deployment with Ollama keeps data on-device and avoids external API dependency, which is valuable for privacy-sensitive support workflows. However, suitability depends on response quality consistency and business-policy grounding.

Conclusion on suitability:

Llama 3.2 3B is suitable for a lightweight offline first-line assistant that handles common intents and triages customer issues. It is not sufficient as a fully autonomous support agent without policy grounding, response validation, and live business-system integrations.

Key limitations:

- No live order/account integration, so responses remain generic.
- Possible hallucinations on policy-specific questions.
- Latency can be higher on CPU-only machines.

Recommended next steps:

1. Add retrieval from an internal policy/FAQ knowledge base.
2. Add guardrails for unknown-policy responses.
3. Compare against one additional local model (for example, Mistral 7B).
4. Introduce a larger test set and a second evaluator for scoring reliability.
