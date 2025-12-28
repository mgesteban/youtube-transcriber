# YouTube Transcript Downloader

A simple Python script to download transcripts/captions from YouTube videos. Built as a learning project to explore the `youtube-transcript-api` library.

## What It Does

- Fetches auto-generated or manually added captions from any YouTube video
- Outputs the transcript to the terminal
- Saves the transcript to a text file

## Requirements

- Python 3.11+
- `youtube-transcript-api` library (v1.0.0 or later)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/youtube-transcriber.git
cd youtube-transcriber
```

### 2. Create a Virtual Environment

```bash
python3.11 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install youtube-transcript-api
```

Or using the requirements file:

```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage (with default video)

```bash
./transcribe.py
```

### With a Specific Video ID

```bash
./transcribe.py VIDEO_ID
```

### Example

```bash
./transcribe.py z1g1kkA1M-8
```

### Finding the Video ID

The video ID is the part after `v=` in a YouTube URL:

```
https://www.youtube.com/watch?v=dQw4w9WgXcQ
                               ^^^^^^^^^^^
                               This is the video ID
```

For short URLs like `https://youtu.be/dQw4w9WgXcQ`, the ID is the part after the final slash.

## The Code

```python
#!/usr/bin/env python3.11
"""
YouTube Transcript Downloader
Fetches captions/transcripts from YouTube videos.
"""

import sys
from youtube_transcript_api import YouTubeTranscriptApi
from youtube_transcript_api.formatters import TextFormatter

video_id = 'dQw4w9WgXcQ'

if len(sys.argv) > 1:
    video_id = sys.argv[1]

ytt_api = YouTubeTranscriptApi()
transcript = ytt_api.fetch(video_id)

formatter = TextFormatter()
formatted = formatter.format_transcript(transcript)

print(formatted)

with open('out.txt', 'wt') as out:
    out.write(formatted + '\n')

print("\n--- Transcript saved to out.txt ---")
```

## Lessons Learned

### API Breaking Changes

This project taught me an important lesson about library versioning. The `youtube-transcript-api` library had a major breaking change in version 1.0.0 (March 2025).

**Old API (no longer works):**
```python
# This was the static method approach - REMOVED in v1.0.0+
transcript = YouTubeTranscriptApi.get_transcript(video_id)  # ❌
```

**New API (v1.0.0+):**
```python
# Now you must create an instance first
ytt_api = YouTubeTranscriptApi()  # ✅
transcript = ytt_api.fetch(video_id)  # ✅
```

**Lesson:** When you get an `AttributeError` saying a method doesn't exist, check the library's release notes — the API may have changed!

### File Encoding Issues

When copying code from web browsers, invisible characters (like BOM markers) can sneak into your file. If you see errors like:

```
./script.py: line 1: ^^?^#!/usr/bin/env: No such file or directory
```

The fix is to recreate the file cleanly without copy-pasting, or strip the invisible characters:

```bash
sed -i '1s/^\xEF\xBB\xBF//' script.py
```

## Limitations

- Only works with videos that have captions/subtitles enabled
- Cannot access private or age-restricted videos
- Requires an internet connection

## Future Ideas

- [ ] Accept full YouTube URLs (not just video IDs)
- [ ] Include timestamps in output
- [ ] Support multiple languages
- [ ] Batch process multiple videos
- [ ] Add error handling for videos without captions
- [ ] Summarize transcripts using an LLM

## License

MIT License - Feel free to use and modify!

## Acknowledgments

- Built with the [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) library
- First successful transcript: An interview with Dr. Fei-Fei Li (creator of ImageNet) on the Tim Ferriss Show
