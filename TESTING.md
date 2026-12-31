# Prototype setup and testing

This independent prototype uses browser Web Speech APIs. It does not connect to Codex automatically or execute commands. No Matrix source code is included.

Download index.html and serve its directory with `python -m http.server 8765 --bind 127.0.0.1`. Open http://localhost:8765/index.html in Chrome or Edge. Browser speech recognition availability varies; recognition may send audio to the browser provider. Do not dictate confidential information.

## Manual acceptance checks (not yet executed)

1. Select Russian, allow microphone access, dictate a sentence and verify transcription.
2. Repeat in English.
3. Copy the prompt and paste it into Codex manually.
4. Paste a response into the response box and verify spoken output and Stop speech.
5. Deny microphone permission and verify an error is displayed; typing should remain available.

The repository is a new prototype, not an established open-source project. Public release and licensing remain pending.
