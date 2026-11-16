# Local setup and CLI use

For Linux installation and Vulkan validation, read [linux-setup.md](linux-setup.md) first. The extraction, transcription, and frame commands below are shared; replace the macOS model-directory prefix with `${XDG_DATA_HOME:-$HOME/.local/share}/meeting-review/models` on Linux.

Use this reference for local transcription setup, migration to another Mac, or the whisper.cpp invocation. Transcription uses maintained CLI tools without custom scripts. Homebrew owns those executable dependencies; the downloaded model is a separate data file reused by all meetings. OBS capture configuration and Dock launchers live in the separate [obs-setup](https://github.com/awantoch/obs-setup) repository; use its [agent setup guide](https://github.com/awantoch/obs-setup/blob/main/docs/agent-setup.md) for recorder migration.

## One-time setup on each Mac

Copy the entire `meeting-review` skill folder to `~/.codex/skills/meeting-review` (or the configured Codex skills directory). Preserve existing customizations when replacing an older copy. Homebrew must already be installed; if absent, use its official installation instructions at https://brew.sh/ rather than assuming `/opt/homebrew` exists.

Install the maintained tools:

```bash
brew install ffmpeg whisper.cpp
```

Download the full Large v3 model once, outside the skill folder. It takes approximately 2.9 GiB. If an existing copy is available from the other Mac, copy it to this location instead of downloading it again.

```bash
mkdir -p "$HOME/Library/Application Support/meeting-review/models"
curl -fL --retry 3 \
  "https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3.bin" \
  -o "$HOME/Library/Application Support/meeting-review/models/ggml-large-v3.bin.part" &&
mv "$HOME/Library/Application Support/meeting-review/models/ggml-large-v3.bin.part" \
  "$HOME/Library/Application Support/meeting-review/models/ggml-large-v3.bin"
```

Run the rename only after a successful download. Skip this download when a valid model is already present. A `.part` file or the Homebrew formula's dummy test model is not a usable model. Confirm `whisper-cli --version`, `whisper-cli --help`, `ffmpeg -version`, and `ffprobe -version`; then transcribe a short speech sample before processing a long meeting. Check logs for the active backend. Apple Silicon supports Metal acceleration; an Intel Mac may require a Homebrew source build and different performance expectations. Do not promise identical speed across Macs.

For isolated microphone/system tracks, also download the small **Silero VAD v6.2.0** helper (approximately 864 KiB). It detects speech before recognition, reducing invented text during silence; full Large v3 still performs the transcription. Skip the download if a valid copy is already present:

```bash
curl -fL --retry 3 \
  "https://huggingface.co/ggml-org/whisper-vad/resolve/main/ggml-silero-v6.2.0.bin" \
  -o "$HOME/Library/Application Support/meeting-review/models/ggml-silero-v6.2.0.bin.part" &&
mv "$HOME/Library/Application Support/meeting-review/models/ggml-silero-v6.2.0.bin.part" \
  "$HOME/Library/Application Support/meeting-review/models/ggml-silero-v6.2.0.bin"
```

The installed `meeting-review` folder contains the review instructions and metadata. Transfer the recognition and VAD models separately for offline migration, and arrange executable dependencies in advance. Installing Homebrew packages and downloading the models requires a network; completed local transcription does not upload the recording.

OBS profiles, scenes, source routing, encoding settings, launchers, and capture verification are maintained in [awantoch/obs-setup](https://github.com/awantoch/obs-setup). Follow that repository's agent setup guide on the recording Mac; no OBS installation or capture-repository clone is required merely to review an existing recording.

## Prepare audio without losing alignment

Inspect streams, labels, and start times with `ffprobe`, then confirm the actual audio content. For this user's usual OBS layout, the full mix is normally `0:a:0`, microphone `0:a:1`, and system audio `0:a:2`; these are zero-based audio-stream indices, not global stream indices. Verify before using them. Create separate 16 kHz mono PCM WAV inputs in the task's work directory. After confirming this layout, extract both with one FFmpeg invocation:

```bash
ffmpeg -n -i "/path/to/meeting.mp4" \
  -map 0:a:1 -vn -ac 1 -ar 16000 -c:a pcm_s16le "/path/to/work/microphone.wav" \
  -map 0:a:2 -vn -ac 1 -ar 16000 -c:a pcm_s16le "/path/to/work/system.wav"
```

Use unused output paths; do not overwrite originals. Create the work and output directories before running the commands. Do not externally trim silence or reorder segments without an explicit timing map: doing so changes the relationship with the video. The CLI's built-in VAD can filter speech internally while returning times mapped to the original WAV. WAV files do not retain the source container's timestamps, so record and account for observed audio/video start offsets and any extraction changes rather than assuming all streams start at zero. For long inputs, chunk only if resource usage or observed failures warrant it, retaining each chunk's original offset and reconciling overlap. Use the original full mix for verification; if isolated tracks are unavailable, extract and transcribe the full mix with `-map 0:a:0` after verifying it.

## Transcribe with the native CLI

Check the installed CLI help because options can change. Launch these two commands concurrently through separate execution-tool calls, capturing separate logs and retaining both process/session handles. Each writes its own JSON and SRT; create the output directory first. Wait for both successful exits and inspect both results before merging:

```bash
whisper-cli \
  -m "$HOME/Library/Application Support/meeting-review/models/ggml-large-v3.bin" \
  -f "/path/to/work/microphone.wav" \
  -l en --vad \
  -vm "$HOME/Library/Application Support/meeting-review/models/ggml-silero-v6.2.0.bin" \
  -mc 0 -ml 1 -sow -ojf -osrt -of "/path/to/outputs/meeting/microphone"
```

```bash
whisper-cli \
  -m "$HOME/Library/Application Support/meeting-review/models/ggml-large-v3.bin" \
  -f "/path/to/work/system.wav" \
  -l en --vad \
  -vm "$HOME/Library/Application Support/meeting-review/models/ggml-silero-v6.2.0.bin" \
  -mc 0 -ml 1 -sow -ojf -osrt -of "/path/to/outputs/meeting/system"
```

Limit concurrency to two transcription processes. Both load Large v3 and share the GPU, so do not promise twice the speed. If resources or observed performance warrant sequential execution, preserve completed work and run only the outstanding jobs sequentially without changing models. Do not start a third full-mix transcription by default. Treat transcription as a dedicated resource-intensive phase: while any job is active, only monitor progress and job health and report status. Wait for all required tracks/chunks and retries to finish, confirm successful exits and usable JSON/SRT outputs, then merge and review transcripts, discover/extract frames, and analyze the meeting. Pause analysis again for any later transcription pass.

Set the known spoken language; use `-l auto` for unknown or multilingual material where appropriate. Preserve source-language speech instead of enabling translation. The output prefixes receive `.json` and `.srt` extensions. `-mc 0` avoids carrying previous text into later windows; `-ml 1 -sow` enables finer word timing, and `-ojf` retains token information. In the tested CLI, transcription segment `offsets` are milliseconds relative to the input WAV, including VAD's restoration of the original input timeline. On the tested Linux build, nested token `offsets` remain on the compressed speech timeline; use the enclosing word-sized transcription segments rather than those nested token times. Inspect the actual schema and units on the installed version rather than assuming it matches another Whisper implementation.

Retain the raw per-track outputs, discard empty/special-token records from the readable transcript, group words into short utterances without crossing long gaps, apply only each track's source/extraction offset to the video timeline, and merge by utterance start time with start/end times and source provenance in structured output. Do not remap already restored VAD times again. Broad segment timing can stretch across silence, and even word timing can misplace short fragments, so use the original audio and nearby frames to check consequential passages. Preserve overlapping utterances and retain overlap flags in structured output; do not infer a turn order or speaker names from track order. Follow SKILL.md's compact readable format: Me for microphone, Them for system audio, with timestamps and no repeated ASR/timing diagnostics beside utterances. Check echoes, suspected duplicates, and text produced during silent stretches against the full mix and isolated audio before reconciliation. If VAD appears to miss speech, retry the affected unfiltered clip and preserve its source offset. Do not treat terminal progress messages as speech.

Retain default GPU acceleration on supported Macs. Large v3 is the accuracy-oriented baseline; do not silently switch to base, Turbo, or a quantized model for speed. If runtime or memory is problematic, explain the observed problem and recommend a smaller/faster model as an explicit tradeoff. Engine speed, decoding settings, and model choice all affect results; avoid comparisons based on benchmarks from different hardware.

The baseline CLI does not identify everyone in a mixed meeting track. OBS's separate microphone/system tracks can help check audio, but two audio tracks do not imply two speakers. Stereo-channel labeling and speaker-turn detection do not establish real names. Add a diarization workflow only when the task calls for it.

## Frame extraction

Use the original video, not the audio derivative. For a chosen time, extract a native-resolution image, then inspect it and refine if blurry or between slides:

```bash
ffmpeg -ss 00:18:42 -i "/path/to/meeting.mp4" \
  -map 0:v:0 -frames:v 1 "/path/to/outputs/meeting/frames/frame_00-18-42.png"
```

Adapt mapping for actual streams and timestamps. Do not save crops or contact sheets at the expense of keeping readable original evidence.

## Maintained sources

- Homebrew installation and model requirement: https://formulae.brew.sh/formula/whisper.cpp
- whisper.cpp project and Apple Silicon support: https://github.com/ggml-org/whisper.cpp
- Official model files and sizes: https://github.com/ggml-org/whisper.cpp/blob/master/models/README.md
- CLI options: https://github.com/ggml-org/whisper.cpp/tree/master/examples/cli
- Built-in VAD and model downloads: https://github.com/ggml-org/whisper.cpp#voice-activity-detection-vad
