# Meeting Review

A Codex skill for turning meeting recordings into timestamped transcripts, summaries, relevant screen captures, decisions, follow-ups, and practical plans.

Transcription runs locally with whisper.cpp's full Large v3 model. OBS microphone and system audio tracks are processed separately and merged using their original recording timestamps. Readable transcripts default to **Me** and **Them**. The skill also accepts recordings from other sources and supplied transcripts.

## Install on macOS or Linux

Clone this repository directly into the Codex skills directory:

```bash
git clone git@github.com:awantoch/meeting-review.git "$HOME/.codex/skills/meeting-review"
```

If that destination already exists, preserve local changes and update its existing checkout rather than cloning over it. Use the configured skills directory if it differs from `~/.codex/skills`.

Follow [local-setup.md](references/local-setup.md) to install FFmpeg and whisper.cpp, download the recognition and VAD models. For Linux (including Omarchy on Apple Silicon), follow [linux-setup.md](references/linux-setup.md). Models and dependencies are installed separately; this repository contains the complete skill folder.

In Codex, attach a recording or provide its local path and ask:

```text
Use $meeting-review to transcribe this meeting, capture relevant frames,
summarize decisions and follow-ups, and propose a practical plan.
```

## Included files

- [SKILL.md](SKILL.md): meeting review instructions.
- [references/local-setup.md](references/local-setup.md): local transcription tools, models, and CLI use.
- [references/linux-setup.md](references/linux-setup.md): Linux installation, Vulkan checks, and model paths.
- `agents/openai.yaml`: Codex skill metadata.

## Optional recording setup

[awantoch/obs-setup](https://github.com/awantoch/obs-setup) separately maintains the OBS profiles, scene collections, recording settings, and Meetings/Camera Dock launchers. Follow its [agent setup guide](https://github.com/awantoch/obs-setup/blob/main/docs/agent-setup.md) to configure another Mac. For Linux Meeting Capture, follow its [Linux guide](https://github.com/awantoch/obs-setup/blob/main/linux/README.md). Capture assets and setup details are kept there so they have one place to maintain.

This review skill works with existing recordings independently of OBS or the capture repository. Recordings, transcripts, and transcription models are not committed here.
