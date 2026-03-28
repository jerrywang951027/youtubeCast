# youtube-cast: Design Document

## Overview

`youtube-cast` is a Claude Code skill that enables Claude to search YouTube and cast the result to a Chromecast device on the local network. The user describes what they want to watch and where — Claude handles everything else.

## Design goals

- **Zero friction**: the user should never need to copy a URL, open a browser, or manually interact with the Chromecast
- **Resilient search**: YouTube search must work reliably across video types (music, tutorials, channels, movie-named queries)
- **Graceful degradation**: if a step fails (no device found, search returns nothing), Claude tells the user clearly and suggests a fix
- **Minimal dependencies**: use widely available CLI tools rather than custom infrastructure

---

## Design flow

```
User request
     │
     ▼
1. Ensure catt is installed
   └─ pip install catt (no-op if already present)
     │
     ▼
2. Search YouTube
   ├─ Primary: yt-dlp "ytsearch1:<query>" --print "%(webpage_url)s\t%(title)s"
   └─ Fallback: pytube Search(<query>).results[0]
     │
     ▼
3. Scan local network for Chromecast devices
   └─ catt scan  →  list of (name, IP, model)
     │
     ▼
4. Select target device
   ├─ User named a device → case-insensitive substring match
   └─ No device named    → first device in scan output
     │
     ▼
5. Cast
   └─ catt -d "<device name>" cast "<youtube watch URL>"
     │
     ▼
6. Confirm to user
   └─ "Casting '<title>' to <device>."
```

---

## External libraries

### yt-dlp

- **Repo**: https://github.com/yt-dlp/yt-dlp
- **Install**: `pip install yt-dlp`
- **Purpose**: YouTube search and URL extraction
- **Why chosen over pytube**: yt-dlp is actively maintained and handles all YouTube page formats, including `movieRenderer` cards (e.g., queries matching movie titles like "Bohemian Rhapsody") that crash pytube v15's search parser. It is the de facto standard for YouTube automation.
- **Usage**:
  ```bash
  yt-dlp "ytsearch1:<query>" --print "%(webpage_url)s\t%(title)s" --no-warnings
  ```
  Returns the YouTube watch URL and video title for the top search result.

### pytube

- **Repo**: https://github.com/pytube/pytube
- **Install**: `pip install pytube` (pre-installed in this environment)
- **Purpose**: Fallback YouTube search if yt-dlp is unavailable
- **Known limitation**: `Search` in pytube v15 crashes with a `KeyError` on `webCommandMetadata` when YouTube returns a `movieRenderer` in search results (affects queries matching film titles). This is a known open bug. Use yt-dlp as the primary search method.

### catt (Cast All The Things)

- **Repo**: https://github.com/skorokithakis/catt
- **Install**: `pip install catt`
- **Purpose**: Chromecast device discovery and video casting
- **Why chosen**: Simple CLI interface, supports all Cast-compatible devices (Chromecast, Google Nest Hub, Nest Mini), no API keys required, pure Python
- **Key commands**:
  | Command | Purpose |
  |---|---|
  | `catt scan` | Discover all Cast devices on local network via mDNS |
  | `catt -d "<name>" cast "<url>"` | Cast a YouTube URL and auto-start playback |
  | `catt -d "<name>" cast_site "<url>"` | Open any website on the Chromecast (does NOT auto-play) |

  > Use `cast`, not `cast_site`, for YouTube URLs. `cast_site` loads the webpage but requires manual interaction to start playback. `cast` hands the YouTube URL directly to the Cast receiver and plays it immediately.

---

## Key design decisions

### yt-dlp as primary, pytube as fallback

pytube is already installed in this environment and works for most queries. However, it crashes on any search result that includes a YouTube `movieRenderer` (a card YouTube shows for movie-named queries). Since this is unrecoverable without patching pytube internals, yt-dlp is used as the primary search method. yt-dlp handles all renderer types correctly.

### `cast` vs `cast_site`

Early testing used `cast_site` because it can handle arbitrary URLs. However, `cast_site` only opens the URL in the Chromecast's browser — the video does not auto-play. The `cast` command uses the native YouTube Cast receiver protocol and starts playback immediately. This was discovered through live testing.

### First-result selection

The first search result from yt-dlp corresponds to YouTube's top organic result for the query, which is almost always the most relevant video. No scoring or re-ranking is applied. If the user's query is ambiguous, they can refine it in a follow-up message.

### Device matching

Device names from `catt scan` are matched case-insensitively using substring matching. This means "living room" matches "Living Room TV", "living room speaker", etc. If multiple devices match, the first match wins. If no device is specified, the first discovered device is used.

---

## Error handling

| Failure | Response |
|---|---|
| yt-dlp not found | Fall back to pytube; if both unavailable, tell user to install yt-dlp |
| Search returns no results | Rephrase query and retry once; if still nothing, tell user clearly |
| No Chromecast devices on network | Tell user to check Wi-Fi and that device must be on same network |
| Device name doesn't match | List all discovered devices and ask user to clarify |
| `catt cast` fails | Show raw error output; suggest checking catt docs or device state |
