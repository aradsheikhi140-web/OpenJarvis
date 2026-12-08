# ULTRON AI Desktop — Phase 2 setup notes

This fork keeps the OpenJarvis runtime and applies a dedicated ULTRON identity.

## Assistant identity

The default agent system prompt now defines ULTRON as the private assistant
identity while identifying OpenJarvis as the underlying platform. It specifies
natural Persian replies when the user writes Persian, a composed analytical
personality, honest reporting, and explicit confirmation for consequential
or external actions.

## Cloud chat provider

The provider is intentionally not hard-coded in this source tree. Choose the
provider/model in the OpenJarvis setup flow or local configuration. API keys
must be stored in the user's local environment or secret store, never committed
to this repository. Do not send API keys in chat messages or screenshots.

## ElevenLabs voice (optional)

The existing speech subsystem supports ElevenLabs. On Windows PowerShell, set
the API key for the current user (replace the placeholder locally):

```powershell
[Environment]::SetEnvironmentVariable('ELEVENLABS_API_KEY', 'YOUR_KEY_HERE', 'User')
[Environment]::SetEnvironmentVariable('ELEVENLABS_VOICE_ID', 'YOUR_VOICE_ID', 'User')
```

Close and reopen the terminal/application after setting environment variables.
Then set the speech section in the local OpenJarvis config
(`~/.openjarvis/config.toml`; on Windows this is under the user's home directory):

```toml
[speech]
tts_backend = "elevenlabs"
voice_id = "YOUR_VOICE_ID"
voice_speed = 1.0
```

Do not commit the real key or voice credentials. Keep a backup of the config.
ElevenLabs availability, Persian pronunciation, latency, and the selected voice
must be tested on the target Windows machine before calling the voice feature
ready. The exact voice of a copyrighted character is not promised.

## Verification boundary

The system prompt and its unit test are updated in source. A complete Python
suite, frontend production build, Windows/Tauri packaging, live provider call,
and live microphone/TTS test still need to be run on the target machine.
