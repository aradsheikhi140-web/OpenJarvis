# ULTRON AI — Gemini API setup (Windows)

This fork uses OpenJarvis's existing Google Gemini cloud provider. No custom
API proxy or hard-coded key is needed.

## 1. Create a Gemini API key

Create a key in Google AI Studio:
https://aistudio.google.com/app/apikey

Keep the key private. Do not paste it into GitHub, source files, screenshots,
or chat messages.

## 2. Install the Google inference extra

From the repository root in PowerShell:

```powershell
python -m pip install -e ".[inference-google]"
```

This installs the optional `google-genai` dependency declared by OpenJarvis.

## 3. Set the key for your Windows user

In PowerShell, replace the placeholder locally:

```powershell
[Environment]::SetEnvironmentVariable("GOOGLE_API_KEY", "PASTE_YOUR_KEY_HERE", "User")
```

Close and reopen PowerShell and the ULTRON app so the process can read it.
Do not put the real key in a committed `.env`, TOML, or Python file.

## 4. Configure Gemini

Use the supplied `configs/openjarvis/ultron-gemini.toml` as the starting
configuration. Copy it to the OpenJarvis user config location
(`~/.openjarvis/config.toml`) or merge its `[engine]` and `[intelligence]`
sections into your existing config. Back up the existing file first.

The selected model is `gemini-2.5-flash`, using the `cloud` engine and
Google provider routing. Model availability can depend on Google's current
API access and account region.

## 5. Verify locally

From the repository root, run:

```powershell
jarvis doctor
jarvis ask "Reply in Persian: سلام، خودت را معرفی کن."
```

If your installed CLI version does not expose `doctor`, check `jarvis --help`
and use the available diagnostics command. A successful response verifies the
API key, package, model access, and network path. This repository change itself
does not verify a live API call.

## Security

Treat the Gemini key like a password. If it is exposed, revoke it in AI Studio
and create a replacement. The key must stay in the local Windows environment.
