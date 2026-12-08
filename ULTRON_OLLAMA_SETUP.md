# ULTRON AI — Ollama setup for Windows

This setup runs the ULTRON model locally. It does not need Gemini, Groq, or any API key.

## 1. Install Ollama

Install Ollama for Windows from https://ollama.com/download/windows and finish the installer.

## 2. Download the model

Open PowerShell and run:

```powershell
ollama pull qwen2.5:3b
```

The model download is several GB. Keep Ollama running after the download.

## 3. Install OpenJarvis

Open PowerShell in the extracted OpenJarvis repository folder (the folder containing `pyproject.toml`), then run:

```powershell
python --version
python -m pip install -e .
```

Use Python 3.11, 3.12, or 3.13. This project currently excludes Python 3.14.

## 4. Configure ULTRON

Copy `configs/openjarvis/ultron-ollama.toml` to:

```text
%USERPROFILE%\.openjarvis\config.toml
```

Create the `.openjarvis` folder if it does not exist. If a config already exists, back it up and merge the supplied sections instead of overwriting unrelated settings.

The config selects the local Ollama engine and `qwen2.5:3b`.

## 5. Start and test

Ollama normally runs in the background after installation. If it is not running, open a separate PowerShell window and run:

```powershell
ollama serve
```

In another PowerShell window, from the OpenJarvis repository folder, run:

```powershell
ollama list
jarvis model list
jarvis ask "به فارسی جواب بده. خودت را به عنوان ULTRON معرفی کن."
```

If `jarvis` is not recognized, close and reopen PowerShell after installation. If `ollama list` does not show `qwen2.5:3b`, run `ollama pull qwen2.5:3b` again.

## Notes

- No API key or cloud account is needed for local text inference.
- The first response may be slower while the model loads.
- This config changes the inference backend; it does not by itself add speech input/output or guarantee the desktop UI is wired to the CLI.
- Do not expose Ollama's local service to the public internet.
