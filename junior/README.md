# Junior – 3D talking assistant (v29)

Junior is a 3D avatar assistant that runs in the browser: full body, facial emotions, hand gestures, lip-sync, voice in and out, memory and a board for tables and charts.

## What's new in v29 (learned from the top "Jarvis" projects on GitHub)

| Feature | Where the idea came from | What it does |
|---|---|---|
| Local brain | [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis) (Apache 2.0, ~20.8k stars), its OpenAI-compatible `/v1/chat/completions` server | Outside claude.ai, Junior thinks with a model on your own laptop: OpenJarvis, Ollama or LM Studio. Replies stream in, so she starts speaking sooner. |
| Memory guard | OpenJarvis `memory/extractor.py` and `MemoryService` | Each fact is cleaned, deduplicated and capped at 200 characters before it is saved. A fact that looks like an instruction or a secret (password, API key, OTP) is never saved. |
| Morning brief | OpenJarvis `agents/morning_digest.py` | Tap ☀ or say "Good morning Junior". You get: greeting, open work, today's top 3, then an action table (who, what, by when). It uses only what she really knows and never invents data. |
| Wake word "Junior" | Common voice-assistant pattern (also used by isair/jarvis; idea only, no code copied) | In hands-free mode, after 8 quiet seconds she goes on standby and wakes when she hears her name anywhere in a sentence. Say "stop" to cut her off mid-answer. |

## Run it

1. Serve this folder over http (opening the file directly blocks the 3D model):
   `python3 -m http.server 8080`, then open http://localhost:8080 in Chrome or Edge.
2. Open Settings, then **Local brain**, and enter one of these:
   - **OpenJarvis:** start it with `OPENJARVIS_CORS_ORIGINS=http://localhost:8080 jarvis serve`. URL `http://localhost:8000/v1`.
   - **Ollama:** start it with `OLLAMA_ORIGINS=http://localhost:8080 ollama serve`. URL `http://localhost:11434/v1`, model e.g. `qwen3:8b`.
3. Tap **Test**, then **Save & connect**.

On claude.ai, Junior keeps using your Claude account as before. The Local brain section only appears outside claude.ai.

## Notes

- Voice input uses the browser's speech recognition (Chrome or Edge). The wake word needs a device voice, not a Claude voice, because the mic must stay open.
- Memory and settings are kept in this browser (localStorage).
- 3D model: VRM sample avatar by pixiv Inc. (VRM Public License 1.0, redistribution and modification allowed).
- See `NOTICE` for third-party credits.
