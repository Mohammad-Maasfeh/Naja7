# Naja7 — AI Contract Analysis Platform

> Upload any contract and get a fast, structured legal review — in English or Arabic.

## Overview

**Naja7** ("najah" / success) is a Streamlit web application that reads legal
contracts and returns clear, structured legal insights. A user uploads a
contract in PDF, Word, or plain-text format, and the app automatically extracts
the text, detects its language, and produces a five-point legal report covering
the contracting parties, missing information, potential risks, recommended
improvements, and an overall legal assessment.

Naja7 is **bilingual**: if an Arabic contract is uploaded, the text is
translated to English for analysis and the final report is translated back to
Arabic for the reader. The analysis can also be tailored to the laws of a
user-specified country/region. After the report is generated, a built-in chat
panel lets the user ask follow-up questions about specific clauses or risks.

Rather than relying on a single AI service, Naja7 orchestrates a **multi-cloud
AI pipeline** — using each provider for what it does best:

- **Azure Translator** for Arabic ⇄ English translation
- **Hugging Face** `industry-bert-contracts` (a legal-domain model) for the core analysis
- **OpenAI GPT-4o-mini** for conversational follow-up questions

## Features

- **Multi-format document parsing** — accepts `.pdf`, `.docx`, and `.txt` files.
- **Automatic language detection** — uses `langdetect` to route Arabic documents through translation.
- **Bilingual round trip** — Arabic contracts are analyzed in English and translated back to Arabic.
- **Country-aware analysis** — optionally tailors the legal review to a specified country/region.
- **Domain-specific legal analysis** — uses a legal-trained model (`industry-bert-contracts`) instead of a generic chatbot.
- **Structured five-point report** — parties, missing information, risks, recommendations, and overall assessment.
- **Conversational chat** — ask follow-up questions about the analyzed contract via GPT-4o-mini.
- **Production-grade API resilience** — handles Hugging Face cold starts (HTTP 503) with automatic timed retries, plus clear messages for auth failures (401/403), missing models (404), and network timeouts.
- **Polished custom UI** — Streamlit interface with custom CSS, a hero section, and a sidebar for model/token configuration.

## Tools & Technologies

- **Language:** Python 3
- **Web framework / UI:** [Streamlit](https://streamlit.io/)
- **Document parsing:** [`pypdf`](https://pypi.org/project/pypdf/) (PDF), [`python-docx`](https://pypi.org/project/python-docx/) (Word), built-in handling (TXT)
- **Language detection:** [`langdetect`](https://pypi.org/project/langdetect/)
- **Translation:** [Azure AI Text Translation](https://learn.microsoft.com/azure/ai-services/translator/) (`azure-ai-translation-text`, `azure-core`)
- **Legal analysis model:** Hugging Face Inference API — `llmware/industry-bert-contracts-v0.1` (via `requests`)
- **Conversational AI:** [OpenAI](https://platform.openai.com/) Python SDK (`openai`, GPT-4o-mini)

## Repository Structure

| File | Description |
|------|-------------|
| `Naja7.py` | The complete Streamlit application: configuration, helper functions (translation, file extraction, Hugging Face querying), the document-analysis pipeline, and the chat interface. |
| `Naja7_report.docx` | Project report / one-pager describing Naja7's purpose, architecture, and design decisions. |
| `README.md` | This file. |
| `.gitignore` | Standard Python ignore rules. |

## How to Run

### 1. Install dependencies

```bash
pip install streamlit python-docx pypdf langdetect requests \
    azure-ai-translation-text azure-core openai
```

### 2. Configure environment variables

The app reads API credentials from environment variables (no keys are stored in
the code). Set the following before running:

```bash
# Azure Translator
export AZURE_TRANSLATOR_KEY="your-azure-translator-key"
export AZURE_TRANSLATOR_ENDPOINT="https://<your-resource>.cognitiveservices.azure.com/"
export AZURE_TRANSLATOR_REGION="your-region"

# Hugging Face (can also be entered in the sidebar at runtime)
export HF_TOKEN="your-huggingface-token"

# OpenAI
export OPENAI_API_KEY="your-openai-key"
```

On Windows PowerShell, use `$env:AZURE_TRANSLATOR_KEY = "..."` instead of `export`.

### 3. Launch the app

```bash
streamlit run Naja7.py
```

Then open the local URL shown in the terminal (usually `http://localhost:8501`),
upload a contract, optionally specify a country, and click **Analyze**.

## Course

University project (Qatar University). The accompanying report does not name a
specific course code.

## Author

**Mohammad Maasfeh** — Qatar University
GitHub: [@Mohammad-Maasfeh](https://github.com/Mohammad-Maasfeh)
