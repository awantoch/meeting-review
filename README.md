# Meeting Review

A Codex skill for turning meeting recordings into timestamped transcripts, summaries, relevant screen captures, decisions, follow-ups, and practical plans.

Transcription runs locally with whisper.cpp's full Large v3 model. OBS microphone and system audio tracks are processed separately and merged using their original recording timestamps. Readable transcripts default to **Me** and **Them**. The skill also accepts recordings from other sources and supplied transcripts.

## Install on another Mac

Clone this repository directly into the Codex skills directory:

```bash
git clone git@github.com:awantoch/meeting-review.git "$HOME/.codex/skills/meeting-review"
```

If that destination already exists, preserve local changes and update its existing checkout rather than cloning over it. Use the configured skills directory if it differs from `~/.codex/skills`.

Follow [local-setup.md](references/local-setup.md) to install FFmpeg and whisper.cpp, download the recognition and VAD models, and configure OBS. Models and dependencies are installed separately; this repository contains the complete skill folder.

In Codex, attach a recording or provide its local path and ask:

```text
Use $meeting-review to transcribe this meeting, capture relevant frames,
summarize decisions and follow-ups, and propose a practical plan.
```

## Included files

- [SKILL.md](SKILL.md): meeting review instructions.
- [references/local-setup.md](references/local-setup.md): local tools, models, OBS settings, and launcher setup.
- `agents/openai.yaml`: Codex skill metadata.
- `assets/obs-meetings/`: optional OBS Meetings app, its icon, and Swift source.

The OBS launcher selects the Meeting Capture profile and scene collection and starts recording, including when OBS is already open and idle. It preserves an active recording. Install the app under `~/Applications/OBS Launchers/` and drag the installed copy into the Dock; see the setup reference for prerequisites.

The included app is built for Apple Silicon with a macOS 13 deployment target. Intel Macs can rebuild it from the included source using the documented commands. Older macOS versions have not been runtime-tested. The app reads OBS's authenticated WebSocket settings locally; credentials are not bundled.

Recordings, transcripts, transcription models, OBS profile exports, and the camera launcher are not included.
