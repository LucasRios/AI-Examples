# AI Examples

> Practical AI and machine learning experiments — OpenAI integrations, generative AI pipelines, prompt engineering, and Python-based ML examples.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT%20%7C%20Whisper-green)
![AWS](https://img.shields.io/badge/AWS-Bedrock-orange)

---

## Overview

A collection of applied AI experiments focused on integration patterns, not toy demos. Each project connects an AI capability (text generation, audio transcription, automation) to a real use case — inside AWS Lambda, SQL Server CLR, or standalone pipelines.

---

## Project Structure

```
AI-Examples/
├── infinite-bedtime-story/   ← Python / FastAPI / React — AWS Bedrock generative pipeline
├── OpenAITraduzirAudio/      ← C# CLR — OpenAI Whisper inside SQL Server
└── SWLinkedInAPI/            ← Node.js — LinkedIn automation experiment
```

---

## Examples

| Project | Description | Stack |
|---|---|---|
| [infinite-bedtime-story](infinite-bedtime-story/) | Generative AI agent on AWS Bedrock — interactive bedtime story with real-time plot twists, Polly narration and Nova Canvas illustrations | Python / AWS Bedrock / React |
| [OpenAITraduzirAudio](OpenAITraduzirAudio/) | OpenAI Whisper audio transcription invoked directly from inside SQL Server via a CLR stored procedure | C# / OpenAI / SQL Server CLR |
| [SWLinkedInAPI](SWLinkedInAPI/) | LinkedIn automation experiment using unofficial API — connection invite listing and sending | Node.js |

---

## Patterns Covered

- **LLM integration** — calling OpenAI GPT models from Python and .NET
- **Audio AI** — Whisper transcription integrated into a database pipeline
- **Generative pipelines** — chaining AI calls on AWS Lambda with Bedrock
- **Prompt engineering** — structured prompt patterns for reliable outputs
- **Automation** — AI-assisted workflow automation

---

## Tech Stack

- **Python 3.10+** — primary scripting language
- **OpenAI API** — Whisper (audio transcription), TTS (text-to-speech)
- **AWS Bedrock** — Amazon Nova (text + image generation), Amazon Polly (neural TTS)
- **Strands Agents SDK** — tool-based agent orchestration on AWS
- **FastAPI + React** — full-stack interface for the bedtime story app
- **C# / SQL Server CLR** — .NET integration embedded in stored procedures
- **Node.js** — automation scripts

## Getting Started

Each project is self-contained. Navigate to the project folder and follow its own setup:

```bash
# Python projects (infinite-bedtime-story)
cd infinite-bedtime-story
python -m venv .venv && .venv\Scripts\activate   # Windows
pip install -r requirements.txt
cp .env.example .env   # fill in your API keys
python main.py

# Node.js projects (SWLinkedInAPI)
cd SWLinkedInAPI
npm install
node index.js
```

The C# project (`OpenAITraduzirAudio`) requires Visual Studio and SQL Server — see the folder's source for deployment instructions.

---

## Security Notes

- **Never commit `.env` files** — use `.env.example` as template and add `.env` to `.gitignore`
- **Credentials via environment variables** — all API keys (OpenAI, AWS, WebDAV) are read from `os.environ` / `Environment.GetEnvironmentVariable`
- **`sessions.json` is gitignored** — LinkedIn auth tokens are ephemeral and must not be tracked

---

## License

MIT
