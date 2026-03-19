# Setup Guide

## 1) Install and verify Ollama

1. Install Ollama for Windows from the official website.
2. Verify installation:

```powershell
ollama --version
```

3. Pull the required model:

```powershell
ollama pull llama3.2:3b
```

4. Optional quick test:

```powershell
ollama run llama3.2:3b
```

Type /bye to exit.

## 2) Set up Python environment

From the project root:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install requests datasets
```

## 3) Run the chatbot experiment

```powershell
python chatbot.py
```

This generates and overwrites eval/results.md.

## 4) Manual evaluation

1. Open eval/results.md.
2. Add manual scores (1-5) for each row in:
   - Relevance
   - Coherence
   - Helpfulness
3. Use the scored results to finalize report.md.

## Troubleshooting

- Connection error to localhost:11434:
  - Ensure Ollama is running in the system tray.
  - Confirm the endpoint in chatbot.py is http://localhost:11434/api/generate.
- Slow responses:
  - Local CPU inference can be slow; this is expected.
- Missing model error:
  - Re-run ollama pull llama3.2:3b.
