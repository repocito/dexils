# dexils

Skills for Dexo, the computer agent. Dexo installs every skill in
this repository into `.claude/skills` in its data folder, at a commit that Dexo pins, and Claude Code
loads them into each of Dexo's runs.

Each folder is one skill: a `SKILL.md` copied unchanged from OpenClaw's own skills, in
[`skills/`](https://github.com/openclaw/openclaw/tree/418d8e850452591f8f64fec014bb725cb63735cb/skills)
of `openclaw/openclaw` at commit `418d8e8`. They were read in full before they were added. None
holds a script, and each tool they install comes from its own author's repository.

| Skill | What it does | What it needs |
|---|---|---|
| `gog` | Gmail, Calendar, Drive, Contacts, Sheets and Docs | [gogcli](https://github.com/openclaw/gogcli) and a Google sign-in |
| `apple-notes` | Apple Notes, on macOS | [memo](https://github.com/antoniorodr/memo) |
| `apple-reminders` | Apple Reminders, on macOS | [remindctl](https://github.com/openclaw/remindctl) |
| `weather` | Current weather and forecasts | Nothing: wttr.in and Open-Meteo need no key |
| `summarize` | Summaries of web pages, videos, podcasts and files | [summarize](https://github.com/steipete/summarize) and a model provider's API key |
| `nano-pdf` | PDF edits from plain instructions | [Nano-PDF](https://github.com/gavrielc/Nano-PDF) and a Gemini API key |
| `sonoscli` | Sonos speakers | [sonoscli](https://github.com/steipete/sonoscli) |
| `spotify-player` | Spotify playback and search | [spogo](https://github.com/openclaw/spogo) or [spotify_player](https://github.com/aome510/spotify-player), and Spotify Premium |
| `openhue` | Philips Hue lights and scenes | [OpenHue CLI](https://github.com/openhue/openhue-cli) and a Hue Bridge |

The skills were written for OpenClaw, so a few lines name OpenClaw's own tools, such as `web_fetch`
and `cron`.

OpenClaw's `things-mac` skill is left out: it installs the newest code of a small project with no
license, at no fixed version, and that tool needs Full Disk Access.

## License

MIT, as OpenClaw's: see [LICENSE](LICENSE).
