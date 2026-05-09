---
name: kokoro-judge-voice
description: Use this skill whenever the user wants Kokoro TTS, spoken judge questions, MP3 audio, voice-enabled Hult Prize Q&A simulation, or text-to-speech output for roleplay. This skill routes simulator question text to the configured Kokoro TTS MCP server and falls back cleanly to text-only mode when audio is unavailable.
---

# Kokoro Judge Voice

## Goal

Generate neutral, professional judge-question audio for the Hult Prize Q&A simulator using the configured Kokoro TTS MCP server.

## Preconditions

- The Kokoro TTS MCP server should be configured in Gemini CLI as `kokoro-tts-mcp`.
- If an existing local server is already configured under another clear Kokoro name, such as `Kokoro-local-TTS`, use that server instead of requiring a duplicate entry.
- Kokoro model weights and voices stay outside this repository.
- Do not clone, vendor, or commit Kokoro model files into this repo.

## Voice Defaults

Use one stable voice assignment per judge for a session. If the MCP server exposes voice selection, use these defaults when available:

- Hult criteria chair: `af_heart`
- Rudiantara: `am_adam`
- Agung Wicaksono: `am_echo`
- Muhamad Fajrin Rasyid: `am_eric`
- Ben Wirawan: `am_michael`
- Mohamad Bijaksana Junerosano: `am_onyx`

Use:

- Language: `en-us`
- Speed: `1.0`
- Style: calm, direct, professional
- Format: MP3

If a requested voice is unavailable, use the server default voice and note the fallback in the transcript.

## Text Preparation

Convert markdown questions into short TTS-ready text:

- Remove headings, bullets, confidence labels, and citations.
- Keep only the judge name and the spoken question.
- Expand abbreviations where helpful, for example "go-to-market" instead of "GTM".
- Keep each audio item focused on one question.

Example:

```text
Rudiantara asks: Your solution depends on adoption at mining gates. What infrastructure, regulation, or trust barrier could block national scale, and how will you handle it?
```

## Output Paths

Save audio files under:

```text
simulator-runs/<timestamp>/audio/
```

Use predictable filenames:

```text
01-hult-criteria-chair.mp3
02-rudiantara.mp3
03-agung-wicaksono.mp3
04-fajrin-rasyid.mp3
05-ben-wirawan.mp3
06-junerosano.mp3
```

For follow-ups, append `-followup-01`.

## MCP Use

When the configured Kokoro TTS MCP tool is available:

1. Send the prepared TTS text to the Kokoro text-to-speech tool.
2. Request MP3 output.
3. Disable S3 upload unless the user explicitly asks for it.
4. Save or move the generated MP3 to the session audio directory when the tool returns a local file path.
5. Add the audio path to the transcript.

If the MCP server or tool is unavailable or disconnected:

```text
Voice mode requested, but Kokoro TTS MCP is not available in this session. Continuing text-only; no audio files were generated.
```

Do not stop the simulator because audio is missing.

## Transcript Note

For each generated file, append:

```markdown
Audio: `simulator-runs/<timestamp>/audio/<filename>.mp3`
```