# youtube-cast

A Claude Code skill that searches YouTube for a video and casts it to a Chromecast device on your local network — automatically, no URL copying or manual setup required.

## How it works

When you tell Claude something like:

> "Cast Bohemian Rhapsody to the living room TV"
> "Play some lo-fi study music on Chromecast"
> "Put the latest Fireship video on my TV"

Claude will:

1. Search YouTube using `yt-dlp` and find the best matching video
2. Scan the local network for Chromecast devices using `catt`
3. Match your requested device by name (or pick the first one found)
4. Cast the video directly — it starts playing automatically

## Requirements

- Python 3.8+
- [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) — for YouTube search
- [`catt`](https://github.com/skorokithakis/catt) — for Chromecast discovery and casting
- A Chromecast or Google Nest device on the same Wi-Fi network as your machine

Install the dependencies:

```bash
pip install catt yt-dlp
```

> The skill will attempt to install `catt` automatically if it's missing, but `yt-dlp` should be pre-installed for best results.

## Installation

### Option 1: Install via Claude Code plugin system (recommended)

Register this repo as a marketplace and install the plugin:

```bash
/plugin marketplace add <your-github-username>/youtubeCast
/plugin install youtube-cast@<your-github-username>/youtubeCast
```

### Option 2: Manual install (local)

Copy the skill directly into your Claude skills directory:

```bash
cp -r skills/youtube-cast ~/.claude/skills/
```

Then add a reference to it in your Claude settings or `CLAUDE.md`.

### Option 3: Install from a local path (Claude Code)

From within the project directory:

```bash
/plugin install local:.
```

## Usage

Just talk to Claude naturally. The skill triggers on any combination of a content request and a casting destination:

| What you say | What happens |
|---|---|
| "Cast Bohemian Rhapsody to living room TV" | Searches, matches device by name, casts |
| "Play lo-fi music on Chromecast" | Searches, uses first device found, casts |
| "Put the latest Fireship video on my TV" | Searches by channel, casts to first device |
| "Watch cooking tutorials on Kitchen Display" | Searches, matches "Kitchen Display", casts |

## Project structure

```
youtubeCast/
├── skills/
│   └── youtube-cast/
│       └── SKILL.md          # Skill instructions for Claude
├── evals/
│   └── evals.json            # Test cases for the skill
├── docs/
│   └── design.md             # Design document
├── .claude-plugin/
│   └── marketplace.json      # Plugin metadata for installation
└── README.md
```
