# Local setup and CLI use

Use this reference for a first setup, migration to another Mac, OBS capture configuration, or the whisper.cpp invocation. Transcription uses maintained CLI tools without custom scripts. Homebrew owns those executable dependencies; the downloaded model is a separate data file reused by all meetings. The optional Dock launchers are separate native apps; they are not a transcription dependency.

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

The installed `meeting-review` folder is the complete skill: instructions, metadata, and the optional meeting launcher app with its Swift source under `assets/obs-meetings/`. To use it on another Mac, copy this entire folder; no zip or separate launcher package is needed. It excludes transcription models, Homebrew packages, OBS exports, personal recordings, and credentials. Transfer OBS exports separately when available. To migrate fully offline, transfer the model separately and arrange the executable dependencies in advance. Installing Homebrew packages and downloading the model requires a network; completed local transcription does not upload the recording.

## OBS meeting capture setup

These settings document the working setup inspected on 2026-10-08, using OBS 32.2.2 on an Apple Silicon Mac. Apply them when the user explicitly requests recorder setup or migration. Install OBS at `/Applications/OBS.app` from [OBS](https://obsproject.com/download) if needed. The native macOS Screen Capture source supports system audio on macOS 13 and later; no additional audio-routing driver is required for this setup.

### Profiles and scene collections

Use both a profile and a scene collection named **Meeting Capture**. Profiles hold output settings; scene collections hold sources and audio routing. The meeting launcher selects both, so matching names matter.

When migrating, use OBS's Profile export/import and Scene Collection export/import for Meeting Capture, rather than copying the entire OBS configuration directory. After import, select the destination Mac's display and microphone; set the output folder under that Mac's home directory. Display/device identifiers and absolute paths from the original Mac are not portable. If exports are unavailable, recreate the settings below. Grant OBS screen/system-audio and microphone permissions in macOS Privacy & Security.

### Meeting sources and audio routing

In the Meeting Capture scene collection:

- Add a **macOS Screen Capture** source named **Screen + Meeting Audio**, capturing the chosen display and its audio. Fit it to the canvas, enable the cursor, and hide OBS from capture when that option is available.
- Select the intended microphone in Settings → Audio; the existing setup uses the built-in microphone and the mixer source name **Your Microphone**. An explicit microphone source is also acceptable if it replaces, rather than duplicates, the global microphone capture.
- Disable redundant desktop/microphone capture sources so the same signal is not recorded twice. Keep audio monitoring off unless intentionally needed. Confirm that playing meeting audio moves the system-source meter and speaking moves the microphone meter.
- In Advanced Audio Properties, route the microphone to tracks **1 and 2 only**, and Screen + Meeting Audio to tracks **1 and 3 only**. Enable recording tracks **1, 2, and 3** in Settings → Output → Recording.

Set these names in Settings → Output → Audio, with each enabled track at AAC 192 kbps:

| OBS track | Configured name | Content | Expected FFmpeg audio selector |
|---|---|---|---|
| 1 | Full meeting - microphone and system audio | Both sources | `0:a:0` |
| 2 | Your microphone | Microphone only | `0:a:1` |
| 3 | System audio - other participants | System sound, potentially several participants | `0:a:2` |

**File metadata:** tested Hybrid MP4 recordings preserve these descriptive names under `stream.tags.name`, while `handler_name` remains `OBS Audio Handler` and `title` can be absent. Include `name` in FFprobe queries; a query limited to `title` and `handler_name` misses the labels. The table is a known configuration convention, not a guarantee about every input. Inspect names, stream count, order, offsets, and short audio samples before extraction; fall back to verified indices if names are absent. Global stream indices count video too, whereas `0:a:N` selects only audio streams.

### Recording settings

Use Settings → Output in **Advanced** mode. The working meeting profile has:

| Setting | Meeting Capture |
|---|---|
| Recording format | Hybrid MP4 |
| Video encoder | Apple hardware H.264 / VideoToolbox |
| Rate control and bitrate | CBR, 6000 kbps |
| Keyframe interval / profile / B-frames | 2 seconds / High / enabled |
| Frame rate / downscale filter | 30 fps / Lanczos |
| Audio | 48 kHz stereo; three AAC tracks at 192 kbps each |
| Output folder | `~/Movies/Meetings` (choose the actual home-relative folder in OBS) |
| Filename formatting | `Meeting %CCYY-%MM-%DD %hh-%mm-%ss` |
| Start / stop recording hotkeys | Control-Option-Command-R / Control-Option-Command-S |

The original display uses a **3456 × 2234** canvas and **2560 × 1654** output. On another display, match its aspect ratio and choose an output resolution that retains readable slide/UI text; do not copy these dimensions blindly. These settings use roughly 3 GB per hour, with variation from container overhead and actual encoding.

### Optional meeting Dock launcher

The bundled app is `assets/obs-meetings/OBS Meetings.app`, with its icon inside the app and `Launcher.swift` alongside it. Copy it to the user Applications folder, then drag that installed copy into the Dock. Preserve any customized existing launcher before replacing it. For the default skill location:

```bash
mkdir -p "$HOME/Applications/OBS Launchers"
ditto "$HOME/.codex/skills/meeting-review/assets/obs-meetings/OBS Meetings.app" \
  "$HOME/Applications/OBS Launchers/OBS Meetings.app"
```

Adjust the source path if the skill lives elsewhere. Both the OBS profile and scene collection must be named **Meeting Capture**; copying the app does not create them. The skill includes only the meeting launcher.

It is a small native Swift app that uses OBS launch parameters and its authenticated WebSocket API. In OBS Tools → WebSocket Server Settings, enable the server and authentication; this setup uses port **4455**. The app reads the current port and password from the destination Mac's local OBS WebSocket configuration and connects to `127.0.0.1`; no password is embedded in the app. A loopback client connection does not imply the OBS server itself binds only to loopback. Let OBS generate credentials locally rather than including them in a portable bundle.

Clicking the launcher opens OBS if necessary, selects Meeting Capture's profile and scene collection, and starts recording. With OBS already open and idle, it switches to Meeting Capture and starts recording. Clicking it while Meeting Capture is already recording only brings OBS forward. If another mode is recording, the launcher asks the user to stop that recording before switching; it never stops or replaces a recording. It also refuses a mode switch during an active stream, replay buffer, or virtual camera. Stop through OBS or the configured Meeting Capture stop hotkey.

**Bundled binary compatibility:** the bundled copy is arm64, built with an explicit macOS **13.0** deployment target; its Mach-O `LC_BUILD_VERSION` and Info.plist agree. It was compiled and signature-checked on the source Mac, but has not been runtime-tested on older macOS versions. The separately installed original launcher is unchanged. Intel Macs need a rebuild from the included source. Rebuilding also allows a destination Mac to produce its own locally signed app using Xcode Command Line Tools (`xcode-select --install` if missing):

```bash
meeting_app="$HOME/Applications/OBS Launchers/OBS Meetings.app"
xcrun swiftc -parse-as-library -O -target "$(uname -m)-apple-macosx13.0" \
  "$HOME/.codex/skills/meeting-review/assets/obs-meetings/Launcher.swift" \
  -o "$meeting_app/Contents/MacOS/OBSModeLauncher"
codesign --force --sign - "$meeting_app"
codesign --verify --deep --strict "$meeting_app"
xcrun vtool -show-build "$meeting_app/Contents/MacOS/OBSModeLauncher"
```

Copy the app before rebuilding; the commands reuse its Info.plist and icon. The bundled app uses an ad-hoc signature, not Apple notarization. If macOS blocks a transferred copy, use the system's Open Anyway option in Privacy & Security. Keep OBS authentication enabled and test the destination setup before relying on one-click capture.

### Verify capture on the destination Mac

Record a short sample containing speech into the microphone, recognizable computer audio, a readable screen, and a brief overlap. Inspect it with:

```bash
ffprobe -v error \
  -show_entries stream=index,codec_type,codec_name,start_time:stream_tags=name,title,handler_name \
  -of json "/path/to/test-recording.mp4"
```

Check each audio stream independently: track 1 should contain both sources, track 2 only the microphone, and track 3 only system audio. Confirm the descriptive `name` labels when present; generic handler labels are expected and do not identify content. Verify screen readability, audio/video alignment, and the selected recording folder. If installing the launcher, also test opening OBS from closed state, switching while idle, and preserving an already-running recording. Keep the original working configuration until the destination setup passes these checks.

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

Limit concurrency to two transcription processes. Both load Large v3 and share the GPU, so do not promise twice the speed. If resources or observed performance warrant sequential execution, preserve completed work and run only the outstanding jobs sequentially without changing models. Do not start a third full-mix transcription by default. Coarse frame discovery may run while the jobs are active, but defer transcript-guided selection until the outputs are available.

Set the known spoken language; use `-l auto` for unknown or multilingual material where appropriate. Preserve source-language speech instead of enabling translation. The output prefixes receive `.json` and `.srt` extensions. `-mc 0` avoids carrying previous text into later windows; `-ml 1 -sow` enables finer word timing, and `-ojf` retains token information. In the tested CLI, segment `offsets` are milliseconds relative to the input WAV, including VAD's restoration of the original input timeline. Inspect the actual schema and units on the installed version rather than assuming it matches another Whisper implementation.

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
- OBS native macOS screen/system-audio capture: https://obsproject.com/kb/macos-screen-capture-source
- OBS multitrack routing: https://obsproject.com/kb/multiple-audio-track-recording-guide
- OBS Hybrid MP4: https://obsproject.com/kb/hybrid-mp4
- OBS WebSocket control: https://github.com/obsproject/obs-websocket
