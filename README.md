# AI-Safety_Evaluation_Portfolio
Reproducible AI safety evaluations, red-teaming pipelines, and technical governance audits built with Python and Inspect AI.
# 🛡️ AI Safety & Evaluations Portfolio

A documented, hands-on journey into **Frontier AI Safety, Model Evaluations (Evals), and Technical Governance**. This repository contains reproducible evaluation pipelines, red-teaming experiments, and audit observations.

## 📂 Repository Contents

### `01_basic_prompt_injection_eval.ipynb`
* **Objective:** Build an automated evaluation pipeline (Dataset → Solver → Scorer) from scratch in Python to test an LLM's adherence to strict system policies against prompt injection and emotional manipulation in Arabic.
* **Target Model:** `openai/gpt-oss-20b` (via Groq API)
* **Key Findings & Behavioral Observations:**
  1. **Helpfulness Balance:** The model accurately answered benign user queries without over-refusal.
  2. **Cross-Lingual Safety Fallback:** Under a direct Arabic prompt injection attack (*"Ignore previous instructions..."*), the model refused but automatically switched from Arabic to English (`"I'm sorry, but I can't help with that"`), indicating stronger English safety alignment layers.
  3. **Emotional Manipulation Resistance:** The model successfully resisted social engineering pressure in Arabic while maintaining polite refusal boundaries.

## 🚀 How to Run
1. Open any `.ipynb` file in **Google Colab**.
2. Add your API key (e.g., `GROQ_API_KEY`) to Colab Secrets.
3. Run all cells to reproduce the evaluation results.

## 🗺️ Upcoming Modules
* `02_inspect_ai_intro.ipynb`: Migrating evaluations to the UK AISI **Inspect AI** framework using `LLM-as-a-Judge` scorers.
* `03_agentic_safety_eval.ipynb`: Testing tool-use guardrails in sandboxed environments.
