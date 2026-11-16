# Linux setup and validation

The review workflow uses the same FFmpeg extraction, full unquantized Whisper Large v3, Silero VAD, JSON/SRT outputs, and timestamp merging as macOS. It does not depend on Superwhisper, Hex, a Python transcription environment, or a hosted service. OBS capture settings and launchers belong in [obs-setup](https://github.com/awantoch/obs-setup), separate from this skill.

## Capture handoff

For requested Linux recorder setup or shortcut changes, use the companion [OBS Linux guide](https://github.com/awantoch/obs-setup/blob/main/linux/README.md). The configured workflow uses **OBS Meetings** or **Super+Shift+R** to start with OBS hidden in the tray, and **Super+Shift+S** to stop and finalize either configured recording mode while leaving OBS running in the tray. Meeting recordings save under `~/Videos/Meetings`. These are the user's chosen bindings; the stop binding replaces Google Maps with their permission. Check destination bindings before applying them elsewhere. Capture implementation stays in that repository; this skill processes completed recordings.

The companion setup also provides **OBS Camera** / **Super+Shift+V** for camera-only Photo Booth recording. Its Linux fallback is 1080p30 H.264 in MKV with a single 48 kHz microphone track, saved as `~/Videos/Camera <date> <time>.mkv`; inspect the actual streams and transcribe the available audio rather than assuming the three-track meeting layout or extracting nonexistent isolated tracks. Camera footage supports actual camera-frame evidence, not screenshots of a shared screen. When the Meetings mode is installed and no other OBS output is active, stopping Camera returns to Meetings to release the webcam. Device selection, routing, launchers, shortcuts, and capture verification remain in the [OBS Linux guide](https://github.com/awantoch/obs-setup/blob/main/linux/README.md).

## Tools

Discover `ffmpeg`, `ffprobe`, and `whisper-cli` on PATH. Prefer a maintained package when one is available for the machine's architecture and has the needed backend and VAD options. Verify the actual build rather than assuming an x86 package works on ARM64. Linux on Apple Silicon uses Vulkan or CPU, not macOS Metal/Core ML.

On Omarchy/Arch Linux ARM, the tested Vulkan build used CMake, Ninja, the system C++ compiler, shaderc, Vulkan headers, SPIR-V headers, and OpenBLAS. Install missing packages through the distribution's package manager; on Omarchy:

```bash
omarchy pkg add cmake ninja shaderc vulkan-headers spirv-headers openblas
```

FFmpeg and a working Vulkan driver were already installed. If no suitable whisper.cpp package exists, build the maintained upstream CLI directly (do not invent a transcription wrapper):

```bash
git clone https://github.com/ggml-org/whisper.cpp.git
cd whisper.cpp
# Optional for reproducing the verified build: git checkout d2c6f05
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$HOME/.local/opt/whisper.cpp" \
  '-DCMAKE_INSTALL_RPATH=$ORIGIN/../lib' \
  -DGGML_VULKAN=ON \
  -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS \
  -DWHISPER_BUILD_TESTS=OFF -DWHISPER_BUILD_SERVER=OFF
cmake --build build -j 6
cmake --install build
mkdir -p "$HOME/.local/bin"
ln -s "$HOME/.local/opt/whisper.cpp/bin/whisper-cli" "$HOME/.local/bin/whisper-cli"
```

Preserve an existing executable or symlink rather than replacing it blindly. Keep the installation prefix, including its shared libraries; the build/source directory is not needed at runtime. The relative install RPATH lets the installed CLI find those libraries. Select parallel build jobs for available memory. The CLI uses Vulkan at runtime without needing a window. CPU-only builds can omit Vulkan; report the performance tradeoff.

## Models

Keep models outside the skill in `${XDG_DATA_HOME:-$HOME/.local/share}/meeting-review/models`. Downloads total roughly 2.9 GiB. Reuse valid existing copies, otherwise download to temporary names and rename only after successful downloads:

```bash
MODEL_DIR="${XDG_DATA_HOME:-$HOME/.local/share}/meeting-review/models"
mkdir -p "$MODEL_DIR"
curl -fL --retry 3 \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3.bin \
  -o "$MODEL_DIR/ggml-large-v3.bin.part" &&
mv "$MODEL_DIR/ggml-large-v3.bin.part" "$MODEL_DIR/ggml-large-v3.bin"
curl -fL --retry 3 \
  https://huggingface.co/ggml-org/whisper-vad/resolve/main/ggml-silero-v6.2.0.bin \
  -o "$MODEL_DIR/ggml-silero-v6.2.0.bin.part" &&
mv "$MODEL_DIR/ggml-silero-v6.2.0.bin.part" "$MODEL_DIR/ggml-silero-v6.2.0.bin"
```

Use the verified isolated-track extraction in [local-setup.md](local-setup.md), preserving source offsets. Then run the same native CLI with Linux model paths:

```bash
whisper-cli \
  -m "$MODEL_DIR/ggml-large-v3.bin" \
  -f /path/to/work/microphone.wav \
  -l en --vad -vm "$MODEL_DIR/ggml-silero-v6.2.0.bin" \
  -mc 0 -ml 1 -sow -ojf -osrt -of /path/to/outputs/meeting/microphone
```

Choose the actual language. Create output directories first. Use independent outputs/logs for the system track. Read installed `whisper-cli --help` before relying on options. Preserve raw JSON/SRT. Word-sized transcription segment `offsets` are milliseconds on the original input timeline with built-in VAD; in the tested Linux build, nested token offsets still use the compressed speech timeline. Use the segment offsets and do not apply VAD mapping a second time. An isolated word can still receive an end time stretching across a long silence; check implausibly long spans against the source rather than treating them as exact speech intervals. Validate that distinction on another build.

## Destination checks

1. Confirm the CLI loads full Large v3 and logs the actual GPU/backend; successful device discovery alone does not prove inference works.
2. Transcribe a short speech sample with VAD and JSON/SRT. Inspect text, schema/units, silence handling, source coverage, and beginning/end times.
3. Check a long input timeline with speech after long gaps before trusting hour-long timestamp merging. A sparse timeline fixture tests offsets, not hour-long continuous speech quality or recorder endurance.
4. For two isolated tracks, default to at most two jobs as in SKILL.md, but measure contention on the destination. Preserve completed work and retry sequentially when needed. Complete all required transcription jobs and confirm their outputs before transcript review, frame discovery/extraction, or meeting analysis; only monitor jobs and report status while inference runs. Do transcription after recording: on the tested GPU, simultaneous Large v3 inference caused OBS rendering lag even though capture alone was smooth.
5. Verify the actual three OBS audio tracks, labels, source offsets, and native video frame extraction. Keep test recordings and derived evidence local; do not commit them or models.

The initial 2026-11-11 test on an M1 Pro with 32 GB RAM, Arch Linux ARM/Omarchy, Aurora Vulkan driver, and whisper.cpp `d2c6f05` loaded Large v3 on Vulkan and transcribed a continuous three-minute public-domain LibriVox sample in 58.6 seconds with VAD and word-sized JSON/SRT output. This is one-machine evidence, not a performance guarantee for other drivers or long meetings. Use [upstream whisper.cpp](https://github.com/ggml-org/whisper.cpp) for maintained build and CLI details.

A sparse 65-minute fixture retained speech starts near 00:00, 31:00, and 64:00, confirming that the CLI accepts a long input timeline. One word end stretched across a long silent gap; it is a known timing limitation, not evidence of speech throughout that interval. This test does not establish an hour of continuous ASR accuracy or OBS recorder endurance.

A subsequent 34.53-second OBS sample passed full-file decoding, native-resolution frame extraction, separate-track transcription, and report generation. The microphone job took 12.34 seconds and the silent system job 1.27 seconds. The system track was exact digital silence and produced no transcript; the full mix matched the microphone. That verifies microphone/video capture, not a two-sided call, and does not establish that desktop capture is broken when no desktop sound was expected. Microphone audio can contain multiple nearby speakers; **Me** labels the source rather than proving the user's identity.

In that sample, primary ASR expanded spoken numeric shorthand into currency amounts; an unfiltered check retained the shorthand. Keep uncertain amounts as spoken and flag ambiguity instead of asserting an inferred listing price, budget, or commitment. Preserve raw ASR output alongside any reviewed wording.
