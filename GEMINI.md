# Gemini CLI Context For VertEYE Q&A Simulator

@./AGENTS.md

## Gemini-Specific Instructions

- Use `AGENTS.md` as the canonical roleplay environment guide.
- Activate the `hultprize-qna-simulator` skill when the user asks to run Hult Prize Q&A, mock judges, panel simulation, Nationals practice, pitch defense, or VertEYE judge roleplay.
- Activate the `kokoro-judge-voice` skill when the user asks for voice, spoken judge questions, audio output, TTS, MP3 generation, or Kokoro.
- Use the repository knowledge sources before improvising:
  - `knowledge-base/README.md`
  - `knowledge-base/hult-core-context.md`
  - `knowledge-base/qa-seeds/participant-qa-seeds.md`
  - `knowledge-base/judge-dossiers/*.md`
  - `knowledge-base/citation-audit.md`
  - `presentation-materials/slides.md`
  - `presentation-materials/script.md`
- Default run prompt:
  `Use the Hult Prize Q&A simulator skill. Run a full panel simulation for VertEYE with Kokoro judge voice enabled.`

