# Customer Support Triage & Structured Extractor (LLM Only)

An LLM-powered pipeline that classifies unstructured customer support messages (Arabic, Franco-Arabic, and English) and extracts validated structured data (`JSON` via `Pydantic`) without using RAG or fine-tuning.

## Key Features
- **Structured Outputs & Validation:** Enforces strict schema validation using `Pydantic` (`category`, `urgency`, `sentiment`, `summary`, `entities`, `suggested_action`).
- **Retry & Resilience:** Handles invalid JSON outputs with self-correction retries, plus `RateLimitError` and network error handling.
- **Multi-Aspect Evaluation:** Benchmarks JSON validity, classification accuracy, entity extraction, and hallucination checks across edge cases (ambiguous inputs, multi-issue messages, mixed languages/dialects).

## Tech Stack
- **LLM Provider / Model:** Groq API (`openai/gpt-oss-120b`) via OpenAI-compatible Python SDK
- **Validation & Data:** `Pydantic`, `pandas`, `python-dotenv` / `Kaggle Secrets`

## Setup & Usage
1. Clone the repository and install dependencies:
   ```bash
   pip install -q openai pydantic pandas python-dotenv
