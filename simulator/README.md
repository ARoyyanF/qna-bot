# Hult Prize Q&A Simulator

This folder documents how to run the VertEYE Hult Prize Nationals Q&A simulator with Gemini CLI and optional Kokoro TTS judge audio.

## What This Adds

- `AGENTS.md`: canonical roleplay environment for agents.
- `GEMINI.md`: Gemini CLI context mirror that imports `AGENTS.md`.
- `.agents/skills/hultprize-qna-simulator/SKILL.md`: panel simulation protocol.
- `.agents/skills/kokoro-judge-voice/SKILL.md`: Kokoro TTS audio protocol.

## Install Gemini CLI

Install Gemini CLI using the current official package:

```powershell
npm install -g @google/gemini-cli
```

Then authenticate by running:

```powershell
gemini
```

Follow the login flow shown by Gemini CLI.

## Link Workspace Skills

Gemini CLI can discover workspace skills from `.agents/skills/`. If the skills do not show up automatically, link them explicitly:

```powershell
gemini skills link .agents/skills --scope workspace
```

Verify:

```powershell
gemini skills list
```

You should see:

- `hultprize-qna-simulator`
- `kokoro-judge-voice`

## Configure Kokoro TTS MCP

Kokoro stays external to this repository. Do not commit Kokoro model weights or cloned third-party server code here.

One compatible MCP server is:

```text
https://github.com/mberg/kokoro-tts-mcp
```

Clone and configure it somewhere outside this repo, download its required model files, and confirm it runs according to that server's README.

Add it to Gemini CLI from this repo:

```powershell
gemini mcp add kokoro-tts-mcp uv --directory <local-kokoro-tts-mcp-path> run mcp-tts.py --scope workspace
```

Verify:

```powershell
gemini mcp list
```

If you already have a Kokoro server configured under another name, such as `Kokoro-local-TTS`, you can use that instead. If the MCP server is not available or disconnected, the simulator still works in text-only mode.

## Run The Simulator

Default voice-enabled prompt:

```powershell
gemini "Use the Hult Prize Q&A simulator skill. Run a full panel simulation for VertEYE with Kokoro judge voice enabled."
```

Text-only prompt:

```powershell
gemini "Use the Hult Prize Q&A simulator skill. Run a full panel simulation for VertEYE in text-only mode."
```

Single-judge drill:

```powershell
gemini "Use the Hult Prize Q&A simulator skill. Drill me as Rudiantara on VertEYE scale, regulation, infrastructure, and trust."
```

## Expected Session Flow

The simulator should:

1. Load the local knowledge base and pitch materials.
2. State that judge behavior is simulated practice, not prediction.
3. Ask one question at a time.
4. Wait for your answer.
5. Score the answer using Hult Prize criteria.
6. Provide a stronger revised answer.
7. Continue through the panel.

When saved outputs are requested, write:

```text
simulator-runs/<timestamp>/transcript.md
simulator-runs/<timestamp>/scorecard.md
simulator-runs/<timestamp>/audio/*.mp3
```

Audio files are created only when Kokoro TTS MCP is configured and available.

## Dry-Run Checklist

Run these before an important practice session:

```powershell
gemini skills list
gemini mcp list
```

Then run:

```powershell
gemini "Use the Hult Prize Q&A simulator skill. Ask one text-only Hult Prize Nationals practice question for VertEYE, then wait for my answer."
```

Confirm:

- The simulator asks one question only.
- The question has a confidence label.
- Judge-specific behavior is framed as public-background inference.
- VertEYE claims come from `presentation-materials/`.
- Scoring references Hult Prize criteria.
