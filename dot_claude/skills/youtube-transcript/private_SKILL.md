---
name: youtube-transcript
description: Get subtitles or plain text for a YouTube video. Use local Whisper transcription with permission when captions are unavailable.
allowed-tools: Bash,Read,Write
---

# Get a YouTube transcript

Use one fresh working directory per video. Keep the paths for subsequent commands. Never select or delete files with wildcards.

## Select the captions

Set `url` to the requested video URL. Use the same shell throughout. Check `command -v yt-dlp`. If missing, use `uvx yt-dlp` in place of `yt-dlp`. Check available tracks and the video title first.

```bash
set -e
work=$(mktemp -d "${TMPDIR:-/tmp}/transcript.XXXXXXXX")
yt-dlp --ignore-config --no-playlist --list-subs -- "$url"
yt-dlp --ignore-config --no-playlist --print title -- "$url"
```

Stop on setup or lookup errors. Report access, network or installation failures separately from missing captions. For setup errors, consult the [installation guide](https://github.com/yt-dlp/yt-dlp#installation).

Set `lang` to one listed language code containing only letters, digits, underscores or hyphens. Use the requested language. Prefer manual captions. If only automatic captions exist in that language, use `--write-auto-subs` instead of `--write-subs`.

```bash
yt-dlp --ignore-config --no-playlist --skip-download --write-subs \
  --sub-langs "$lang" --sub-format vtt -o "$work/video.%(ext)s" -- "$url"
vtt="$work/video.$lang.vtt"
test -s "$vtt"
```

Check the actual file even if the command succeeded. If a track uses another format, select that track and convert it with `--convert-subs vtt` and FFmpeg. If other languages are available, report them before considering audio.

## Use audio only when captions are unavailable

1. Get the duration and estimated audio size. Report unknown values explicitly.
2. Obtain permission to download the audio and transcribe it locally. Wait for the answer.
3. Check `command -v whisper` and `command -v ffmpeg`. Explain any required installation, model download and disk use. Obtain permission before installation or a large download.
4. If approved, install missing Whisper with `uv tool install openai-whisper`. Use the base model. Let Whisper detect the language unless the user specifies it.

```bash
yt-dlp --ignore-config --no-playlist -f bestaudio \
  --print '%(duration)s %(filesize,filesize_approx)s' -- "$url"
```

Run these steps only after approval. Stop on the first failure.

```bash
yt-dlp --ignore-config --no-playlist -x --audio-format mp3 \
  -o "$work/audio.%(ext)s" -- "$url"
audio="$work/audio.mp3"
test -s "$audio"
whisper "$audio" --model base --output_format vtt --output_dir "$work"
vtt="$work/audio.vtt"
test -s "$vtt"
```

## Deliver the transcript

Keep the WebVTT file for timestamped output. For plain text, parse the cues in time order with `uv run --with webvtt-py`. The following example removes only matching lines shared by overlapping cues. It preserves repeated speech at separate times.

```bash
uv run --with webvtt-py - "$vtt" "$work/transcript.txt" <<'PY'
import sys
import webvtt

def milliseconds(timestamp):
    hours, minutes, seconds, fraction = map(int, timestamp.replace(".", ":").split(":"))
    return ((hours * 60 + minutes) * 60 + seconds) * 1000 + fraction

previous, end = [], 0
with open(sys.argv[2], "x", encoding="utf-8") as output:
    for cue in webvtt.read(sys.argv[1]):
        lines = cue.text.splitlines()
        overlap = 0
        if milliseconds(cue.start) < end:
            for n in range(min(len(previous), len(lines)), 0, -1):
                if previous[-n:] == lines[:n]:
                    overlap = n
                    break
        for line in lines[overlap:]:
            print(line, file=output)
        previous, end = lines, milliseconds(cue.end)
PY
```

Verify the requested output contains text. Save it at a new path with a safe filename based on the video title. Treat the title as data. Preserve existing files. Report the final path, language and source.

Remove only temporary captions from this run after checking the saved output. Obtain explicit consent before deleting the exact audio file. If the user keeps it, report its path.
