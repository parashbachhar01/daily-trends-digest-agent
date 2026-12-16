# Daily Trends Digest Agent — Ollama Edition

A local AI news agent that reads five RSS feeds, deduplicates articles, asks an Ollama model to select and summarize five stories, generates brand-specific post ideas, validates source links, and saves a Markdown digest.

## 1. Install Ollama

Download and install Ollama: https://ollama.com/download

On Windows, Ollama runs in the background and exposes its local API at `http://localhost:11434`.

Official documentation:
- Quickstart: https://docs.ollama.com/quickstart
- API: https://docs.ollama.com/api
- Structured outputs: https://docs.ollama.com/capabilities/structured-outputs

## 2. Download a local model

Open PowerShell or Command Prompt:

```powershell
ollama pull llama3.2
```

Test it:

```powershell
ollama run llama3.2
```

Type a question, then type `/bye` to exit.

The default model is `llama3.2`. It is a relatively small model suitable for a first local prototype. Model download size and runtime performance depend on the model and your hardware.

## 3. Set up the Python project

Python 3.10 or newer is recommended.

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Create your configuration file:

```powershell
Copy-Item .env.example .env
```

Edit `.env` to configure the brand, industry, model and schedule. No OpenAI key is needed.

## 4. Run once

Make sure Ollama is running, then:

```powershell
python main.py --once
```

The report is saved under `digests/`.

## 5. Run every day

```powershell
python main.py
```

The scheduler runs daily at 8:00 AM Asia/Kathmandu by default. Keep the Python process and computer running. For unattended production use, deploy on an always-on machine or use a reliable OS/cloud scheduler.

## 6. Change the model

Set `OLLAMA_MODEL` in `.env` to a model you have pulled locally. The model name must match `ollama list`.

For example, if you pull another model:

```powershell
ollama pull qwen2.5:3b
```

Then set:

```env
OLLAMA_MODEL=qwen2.5:3b
```

## Agent workflow

1. `check_ollama()` — checks local service and model availability.
2. `fetch_news()` — RSS collection tool.
3. `analyze_with_ollama()` — local LLM analysis and content ideation.
4. URL validation — only accepts links from collected articles.
5. `render_markdown()` — formats the report.
6. `run_agent()` — orchestrates the workflow.
7. APScheduler — triggers the workflow daily.

## Reliability notes

- RSS feed availability and article volume can vary.
- The agent refuses to invent five stories if fewer than five articles are collected.
- It validates each returned source URL against the collected RSS links.
- Model-generated summaries can still contain errors. Review the original article before publishing.
- Local inference has no per-request OpenAI API charge, but uses your computer's RAM, CPU/GPU, electricity and storage.
