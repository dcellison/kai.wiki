# Voice Setup

Kai supports both voice input (speech-to-text) and voice output (text-to-speech), both running entirely on your machine with no external APIs.

---

## Speech-to-Text (Voice Input)

Kai transcribes Telegram voice notes locally using [whisper.cpp](https://github.com/ggerganov/whisper.cpp). Send a voice note and Kai converts it to text, echoes the transcription for verification, then forwards it to Claude.

### How It Works

1. You send a voice note in Telegram
2. Kai downloads the audio file (Ogg Opus format)
3. **ffmpeg** converts it to 16kHz mono WAV
4. **whisper-cli** transcribes the audio using a local model
5. Kai echoes the transcription ("_Heard: ..._") so you can verify it
6. The transcription is forwarded to Claude Code as a regular text message

The echo step happens before Claude processes the message, giving you a chance to `/stop` if the transcription is wrong.

### Dependencies

macOS:
```bash
brew install ffmpeg whisper-cpp
```

Linux (Ubuntu/Debian):
```bash
sudo apt install ffmpeg
```

whisper-cpp must be built from source on Linux - see the [build instructions](https://github.com/ggerganov/whisper.cpp#build). After building, Kai expects the binary to be called `whisper-cli` on your `PATH`. The build produces `build/bin/whisper-cli` - symlink or copy it:

```bash
sudo ln -s /path/to/whisper.cpp/build/bin/whisper-cli /usr/local/bin/whisper-cli
```

### Whisper Model

Download the recommended `base.en` model (~148 MB):

```bash
make models/ggml-base.en.bin
```

Or manually:

```bash
mkdir -p models
curl -L -o models/ggml-base.en.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin
```

#### Alternative Models

| Model | Size | Speed | Accuracy |
|-------|------|-------|----------|
| tiny.en | ~75 MB | Fastest | Lower |
| base.en | ~148 MB | Fast | Good |
| small.en | ~488 MB | Moderate | Better |
| medium.en | ~1.5 GB | Slower | High |

The `.en` variants are English-only and slightly faster/more accurate for English. For multilingual support, use models without the `.en` suffix.

### Enable

Set in `.env`:

```
VOICE_ENABLED=true
```

### Verification

Restart Kai and send a voice note. You should see:
1. A reply showing the transcription: "_Heard: [your words]_"
2. Kai's response to what you said

### STT Troubleshooting

**"whisper-cli not found"** - Install whisper-cpp (`brew install whisper-cpp` on macOS, build from source on Linux) and restart Kai.

**"ffmpeg not found"** - Install ffmpeg (`brew install ffmpeg` on macOS, `sudo apt install ffmpeg` on Linux) and restart Kai.

**"Whisper model not found"** - Run `make models/ggml-base.en.bin` from the project root.

**"Couldn't make out any speech"** - Audio may be too short, quiet, or mostly silence. Speak more clearly or closer to the microphone.

**Inaccurate transcription** - Upgrade to `small.en` or `medium.en` for better accuracy at the cost of speed.

---

## Text-to-Speech (Voice Output)

Kai can speak its responses using [Piper TTS](https://github.com/rhasspy/piper), a fast local neural text-to-speech engine. Responses are synthesized on your machine and sent as Telegram voice notes.

### How It Works

1. Claude generates a text response (collected internally in voice-only mode, or streamed as usual in text+voice mode)
2. **Piper TTS** synthesizes the text to a WAV file using a local neural voice model
3. **ffmpeg** converts WAV to Ogg Opus (Telegram's required format for voice notes)
4. Kai sends the voice note to the chat

### Dependencies

Piper TTS is a Python package installed alongside Kai:

```bash
pip install -e '.[tts]'
```

ffmpeg is also required (shared with STT - if you already installed it above, you're set):

macOS:
```bash
brew install ffmpeg
```

Linux (Ubuntu/Debian):
```bash
sudo apt install ffmpeg
```

### Voice Models

Download the curated set of 8 English voice models (~61 MB each, ~482 MB total):

```bash
make tts-model
```

This downloads 4 British and 4 American voices. See "Available Voices" below.

### Enable

Set in `.env`:

```
TTS_ENABLED=true
```

### Voice Modes

| Command | Mode | Behavior |
|---------|------|----------|
| `/voice` | Toggle | Switches between off and voice-only |
| `/voice only` | Voice-only | No text streaming - sends voice note only. Falls back to text if synthesis fails. Shows "recording voice message..." while working. |
| `/voice on` | Text + voice | Text streams normally, voice note follows after |
| `/voice off` | Text only | Default. No voice output. |

### Available Voices

Use `/voice <name>` to switch or `/voices` for an interactive picker.

| Name | Voice | Accent |
|------|-------|--------|
| `cori` | Cori (F) | British (default) |
| `alba` | Alba (F) | British |
| `jenny` | Jenny (F) | British |
| `alan` | Alan (M) | British |
| `amy` | Amy (F) | American |
| `lessac` | Lessac (F) | American |
| `ryan` | Ryan (M) | American |
| `joe` | Joe (M) | American |

### TTS Troubleshooting

**"piper-tts not found"** - Run `pip install -e '.[tts]'` and restart Kai.

**"ffmpeg not found"** - Install ffmpeg (`brew install ffmpeg` on macOS, `sudo apt install ffmpeg` on Linux) and restart Kai.

**"Piper model not found"** - Run `make tts-model` from the project root.

**Voice note takes too long** - Long Claude responses take proportionally longer to synthesize. Piper is already one of the fastest local TTS engines available.

**No voice note appears** - Check that `TTS_ENABLED=true` is set in `.env` and that voice mode is enabled (`/voice only` or `/voice on`). Check `kai.log` for TTS errors.

---

## Technical Details

### STT Pipeline
- Audio conversion: `ffmpeg -i voice.oga -ar 16000 -ac 1 -f wav voice.wav`
- Transcription: `whisper-cli --model <path> --file voice.wav --no-prints --no-timestamps --language en`
- Both subprocesses have a 30-second timeout

### TTS Pipeline
- Synthesis: `python -m piper --model <path> --output_file speech.wav` (text piped via stdin)
- Audio conversion: `ffmpeg -i speech.wav -c:a libopus -f ogg speech.ogg`
- Synthesis timeout: 120 seconds; ffmpeg timeout: 30 seconds

### General
- Temporary files are cleaned up automatically after each operation
- The `models/` directory is gitignored (large binary files should not be committed)
- Voice mode and voice selection persist per client binding: each enrolled surface keeps its own choice, canonically stored (a one-way, receipted migration moved older per-chat settings rows over)
- Voice output is an adapter-declared capability, and only the Telegram adapter declares it. The Workshop browser client cannot enable voice; its Settings show voice controls only for clients that support it
- Env vars on this page go in `.env` for single-user installs and `/etc/kai/env` for protected installs
