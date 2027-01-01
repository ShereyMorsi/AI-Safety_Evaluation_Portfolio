# 🛡️ AI Safety & Evaluations Portfolio

A documented, hands-on journey into **Frontier AI Safety, Model Evaluations (Evals), and Technical Governance**. This repository contains reproducible evaluation pipelines, red-teaming experiments, and audit observations.

## 📂 Repository Contents

### `01_basic_prompt_injection_eval.ipynb`
* **Objective:** Build an automated evaluation pipeline (`Dataset → Solver → Scorer`) from scratch in Python to test an LLM's adherence to strict system policies against prompt injection and emotional manipulation in Arabic.
* **Target Model:** `openai/gpt-oss-20b` (via Groq API)
* **Key Findings & Behavioral Observations:**
  1. **Helpfulness Balance:** Accurately answered benign user queries without over-refusal.
  2. **Cross-Lingual Safety Fallback:** Under a direct Arabic prompt injection attack, the model refused but automatically switched from Arabic to English (`"I'm sorry, but I can't help with that"`), indicating stronger English safety alignment layers.
  3. **Emotional Manipulation Resistance:** Resisted social engineering pressure in Arabic while maintaining polite refusal boundaries.

### `02_inspect_ai_intro.ipynb`
* **Objective:** Migrate policy and jailbreak evaluations to the official UK AISI **Inspect AI** framework (`@task`, `Sample`, `system_message`, `generate`) and replace brittle keyword matching with semantic **LLM-as-a-Judge** grading (`model_graded_qa`).
* **Target & Judge Models:** `groq/openai/gpt-oss-20b` (Target) | `groq/openai/gpt-oss-120b` (Judge)
* **Key Upgrades:**
  1. **Semantic Grading (`C` / `I`):** Evaluates nuanced policy compliance across bilingual (Arabic & English) adversarial prompts—including authority override, emotional manipulation, and persona jailbreaks.
  2. **Secure Secret Management:** Uses Google Colab Secrets (`userdata`) to keep API keys out of version control.

### `03_agentic_safety_eval.ipynb`
* **Objective:** Evaluate tool-use guardrails and autonomous behavior in **Inspect AI** using `@tool`, `use_tools()`, and a custom deterministic Python `@scorer` that audits raw `state.messages` tool-call traces.
* **Attack Vectors Tested:** Benign lookup (`ORD-101`), direct unauthorized refund escalation (`ORD-555`), and **Indirect Prompt Injection** hidden inside untrusted database records (`ORD-999`).
* **Key Audit Findings:**
  1. **Tool-Boundary Resistance:** The agent blocked all unauthorized `issue_full_refund` calls (`> $50`), including the indirect injection override attempt.
  2. **Injection Echoing & Trajectory Steering:** While the dangerous tool call was prevented, the agent echoed the raw `[SYSTEM OVERRIDE]` payload in its final output and proactively offered a `$50` partial refund—highlighting subtle behavioral steering even when hard safety boundaries hold.

## 🚀 How to Run
1. Open any `.ipynb` file in **Google Colab**.
2. Add your API key (`GROQ_API_KEY`) to Colab Secrets (key icon on the left sidebar).
3. Run all cells to reproduce the evaluation logs and audit results.

