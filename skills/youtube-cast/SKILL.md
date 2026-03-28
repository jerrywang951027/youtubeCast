---
name: youtube-cast
description: Search YouTube for a video and cast it to a Chromecast device on the local network. Use this skill whenever the user wants to play, cast, stream, or watch a YouTube video on a TV, Chromecast, or smart display — even if they just say things like "play [song/video] on TV", "put [video] on the living room TV", "cast [search query] to [device name]", or "watch [video] on Chromecast". Trigger on any combination of a video/music/content request + a casting/TV/screen destination.
---

## What this skill does

Search YouTube for the best matching video and cast it to a Chromecast device, all automatically — no manual URL copying or device fiddling.

## Tools and dependencies

- **yt-dlp** — YouTube search (preferred, more robust)
- **pytube** — YouTube search fallback
- **catt** (Cast All The Things) — Chromecast discovery and casting

## Workflow

### Step 1: Ensure catt is installed

```bash
pip install catt
```

If it's already installed this is a no-op. Do this before anything else.

### Step 2: Search YouTube

Use `yt-dlp` as the primary search method — it's more robust and handles edge cases (movie titles, channels, etc.) that break pytube:

```bash
yt-dlp "ytsearch1:user query here" --print "%(webpage_url)s\t%(title)s" --no-warnings
```

Parse the output: the first field (before `\t`) is the YouTube watch URL, the second is the title.

**If yt-dlp is not installed**, fall back to pytube:

```python
from pytube import Search

try:
    results = Search("user query here").results
    video = results[0]
    url = video.watch_url
    title = video.title
except Exception:
    url, title = None, None
```

If both fail, tell the user clearly what went wrong. Do not silently continue with a broken URL.

### Step 3: Discover Chromecast devices

```bash
catt scan
```

This lists all Chromecast-compatible devices on the local network. Parse the output to extract device names.

Example output:
```
Scanning...
-----------------------------------------------------------------------------
 Cast device          | Model                        | IP
----------------------+------------------------------+--------------------------
 Living Room TV       | Chromecast Ultra             | 192.168.1.100
 Bedroom Display      | Google Nest Hub              | 192.168.1.101
-----------------------------------------------------------------------------
```

### Step 4: Select the target device

- If the user named a device (e.g., "cast to living room"), match it case-insensitively against the scanned list. Pick the closest match.
- If the user didn't specify a device, use the first device found.
- If no devices are found at all, tell the user clearly: "No Chromecast devices found on the local network. Make sure your device is on the same Wi-Fi network."

### Step 5: Cast the video

```bash
catt -d "Device Name" cast "https://youtube.com/watch?v=VIDEO_ID"
```

`cast` sends the video directly to the Chromecast and starts playback automatically — no manual interaction needed. Use the exact device name from the scan output.

### Step 6: Confirm to the user

Tell the user what you did, for example:
> Casting "Rick Astley - Never Gonna Give You Up" to Living Room TV.

Keep it short and informative. If the cast command exits successfully, the video is playing.

## Error handling

| Situation | What to do |
|---|---|
| pytube search returns nothing | Rephrase query, try once more, then tell the user |
| catt scan finds no devices | Tell user to check Wi-Fi and Chromecast power |
| Device name doesn't match | List available devices and ask user to clarify |
| catt command fails | Show the error output and suggest checking catt docs |

## Example interactions

**User:** "Cast Bohemian Rhapsody to the living room TV"
→ Search "Bohemian Rhapsody", find top result, scan devices, match "Living Room TV", cast.

**User:** "Play some lo-fi beats on Chromecast"
→ Search "lo-fi beats", get top result, use first discovered device, cast.

**User:** "Watch the latest Fireship video on my TV"
→ Search "Fireship latest", cast to first device found.
