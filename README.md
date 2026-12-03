Hear the voices and read casting notes at [Voice Field Guide](https://voicefieldguide.com).

# Prestige Voices

**Premier voices. Make it sound exceptional.**

Prestige Voices is a collection of fifteen ElevenLabs voices for narration, short video, support and fiction. The agent skill matches your project to a shortlist, links real previews, and writes a script for the voice you choose. With your own ElevenLabs key and approval, its optional helpers can add that voice to My Voices and generate audio.

![The audition page with a shortlist for an onboarding video](assets/screenshot-shortlist.png)

[Audition the collection](https://bilbop1.github.io/prestige-voices/) · [Install the agent skill](#install) · [Voice Field Guide](https://voicefieldguide.com/for-agents)

[Watch the 22-second launch demo](https://github.com/bilbop1/prestige-voices/releases/download/v1.0.1/prestige-voices-launch.mp4). The `/brag` poster, storyboard and share copy are in [`brag-output/`](brag-output/).

## Hosted MCP Server (No API Key Required)

Connect the live Streamable HTTP MCP server directly from Claude Code, Cursor, Windsurf, or any MCP client to shortlist ElevenLabs voice IDs (`match_voices`, `browse_voices`, `get_voice`) with fixed audio previews and zero API key setup:

```bash
claude mcp add --transport http voice-field-guide https://casting.voicefieldguide.com/mcp
```

Or add to `.mcp.json` / Cursor / Windsurf:

```json
{
  "mcpServers": {
    "voice-field-guide": {
      "type": "http",
      "url": "https://casting.voicefieldguide.com/mcp"
    }
  }
}
```

Full MCP tool schema & setup guide: [voicefieldguide.com/mcp](https://voicefieldguide.com/mcp).

[![Prestige Voices MCP connector](https://glama.ai/mcp/connectors/io.github.bilbop1/prestige-voices/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.bilbop1/prestige-voices)

Browse the live tool definitions, quality score, and test the server online with MCP Inspector on the [Glama MCP directory](https://glama.ai/mcp/connectors/io.github.bilbop1/prestige-voices). Migrating off the 19 expiring ElevenLabs Default voices before December 31, 2026? See the [Default Voice Replacement Guide](https://voicefieldguide.com/elevenlabs-default-voices/) and [Codebase / n8n Scanner](https://voicefieldguide.com/tools/default-voice-scanner).

## Install

For Claude Code, Codex, Cursor, OpenCode and other agents supported by the [skills CLI](https://github.com/vercel-labs/skills), run this in your terminal and choose your agent:

```
npx skills add bilbop1/prestige-voices
```

This installs [`skills/prestige-voices/`](skills/prestige-voices/), including the optional Python helpers. Casting and script drafting need no ElevenLabs key. Local helpers need Python 3.9 or newer and no third-party Python packages. Adding a shared voice needs your key and explicit approval; generating audio also uses your credits.

For the Claude Code plugin, run these inside Claude:

```
/plugin marketplace add bilbop1/prestige-voices
/plugin install prestige-voices@prestige-voices-marketplace
```

From your shell, run `claude plugin marketplace add bilbop1/prestige-voices`, then `claude plugin install prestige-voices@prestige-voices-marketplace`. Start a new Claude session after installing. The marketplace still installs [`directory-plugin/`](directory-plugin/), the existing casting-only bundle. It links previews and writes scripts, with no executable helpers, Python requirement or key handling. The `npx skills` installation includes the add and generation helpers; the marketplace plugin does not.

The agent skill and repository release are 1.1.0. The frozen marketplace bundle stays at 1.0.1 while its directory review is pending.

## Use it

```
/prestige-voices 45-second onboarding video showing dentists how to connect their calendar. Calm, not salesy.
```

You can also ask in plain words, like "which voice should I use for my trailer?" Your agent can select the skill from that request. Some Claude Code versions list the plugin command as `/prestige-voices:prestige-voices`.

What happens next:

1. Your agent shortlists two or three voices for that exact job and explains why each one fits.
2. You listen. Every voice has a real preview sample of 7 to 13 seconds. These are existing recordings, not audio made for your request.
3. You pick one, and the agent writes the script at that voice's pace.
4. It gives you the voice ID and ElevenLabs share link. The `npx skills` version can offer to add the voice and generate audio with your key and approval.

The installed plugin reads its bundled catalog to cast voices and write scripts. It links to auditions and ElevenLabs, where you generate audio separately. The directory bundle is in [`directory-plugin/`](directory-plugin/).

The standalone catalog tool also works on its own after cloning or downloading this repository, with no API key:

```
python3 skills/prestige-voices/scripts/voices.py recommend "trailer for a sci-fi audio drama"
python3 skills/prestige-voices/scripts/voices.py show "Titan Epic"
python3 skills/prestige-voices/scripts/voices.py showcase --out prestige-voices.html --open
```

The last command writes a single-page audition board where you can play every voice side by side. The same page is in [`showcase/index.html`](showcase/index.html).

## The collection

| Voice | Made for | Listen |
|---|---|---|
| **Titan** | Serious explainers, Documentary, Story recaps | [8s preview](https://voicefieldguide.com/audio/A02_003_dtSEyYGNJqjrtBArPCVZ_preview.mp3) |
| **Jett** | YouTube explainers, Commentary, Short stories | [10s preview](https://voicefieldguide.com/audio/A03_001_Hi6tnmUNNYzDCgW5eJyH_preview.mp3) |
| **Derek** | News-style video, Digital updates, Event coverage | [8s preview](https://voicefieldguide.com/audio/A05_001_YgrS0YQVeTTwGJKRYx5E_preview.mp3) |
| **Pulse** | Trending stories, Reels, Short updates | [9s preview](https://voicefieldguide.com/audio/A07_001_mhgBlD8CmCSdwLDOIJpA_preview.mp3) |
| **Dexter** | Support videos, Onboarding, Training | [8s preview](https://voicefieldguide.com/audio/A13_002_Smxkoz0xiOoHo5WcSskf_preview.mp3) |
| **Bilbop** | YouTube Shorts, Creator content, Social video | [8s preview](https://voicefieldguide.com/audio/A01_001_R23cI2hqxAhT17IXmY7O_preview.mp3) |
| **Heisenberg** | Long-form video, Education, Narration | [9s preview](https://voicefieldguide.com/audio/A02_002_iEBOK9alpKauGRvBSsFi_preview.mp3) |
| **Titan Epic** | Sci-fi, Trailers, Story podcasts | [13s preview](https://voicefieldguide.com/audio/A02_004_f5KRUAmxOzuhrrp8V3zv_preview.mp3) |
| **Reverend** | Faith-based content, Monologues, Motivation | [12s preview](https://voicefieldguide.com/audio/A04_001_87tjwokZlpNU7QL3HaLP_preview.mp3) |
| **Drift** | Relaxation, Comfort reads, Intimate narration | [13s preview](https://voicefieldguide.com/audio/A06_001_pampc2KWlRlw8L7yICFx_preview.mp3) |
| **Havoc** | Southern gothic, Folklore, Trailers | [10s preview](https://voicefieldguide.com/audio/A08_001_dtVZnErhiiosqofxDzSH_preview.mp3) |
| **Timber** | History, Tall tales, Deep dives | [9s preview](https://voicefieldguide.com/audio/A09_001_1gcivRWlUUhp7wLqy7GB_preview.mp3) |
| **Felix** | Animated content, Viral storytelling, Motivation | [9s preview](https://voicefieldguide.com/audio/A10_001_9IP7wm1J29XaLxnNLxev_preview.mp3) |
| **Snap** | Hooks, Reels, Sales scripts | [8s preview](https://voicefieldguide.com/audio/A11_001_gWaDC0oXAheKoZfljzuI_preview.mp3) |
| **Reel** | Short content, Sales calls, Clips | [8s preview](https://voicefieldguide.com/audio/A12_001_JKbdwi8BFwQlr1n3fwoT_preview.mp3) |

The source metadata lists English for all fifteen voices.

<details>
<summary>Fit notes</summary>

Each voice is at its best on certain material. These notes help you get the most from each one.

- **Titan:** the weight can flatten light or playful topics.
- **Jett:** speed exposes padding, so trim the script first.
- **Derek:** formal by default. Test names and dates first.
- **Pulse:** best on light recaps. Heavy news wants a steadier voice.
- **Dexter:** built for clarity, so hype copy sounds polite.
- **Bilbop:** made for short pieces. The energy wears on a listener over several minutes.
- **Heisenberg:** unhurried. Under a minute, a quicker voice fits more words.
- **Titan Epic:** save it for scripts with real stakes. Plain information sounds overacted.
- **Reverend:** use it when a preacher's voice belongs in the script.
- **Drift:** keep the mix sparse. It disappears under loud music.
- **Havoc:** the accent and grit are the point. Neutral corporate copy is the wrong home.
- **Timber:** the regional warmth is a choice that may not suit global corporate audiences.
- **Felix:** big swings. Not for instructions or news.
- **Snap:** built for the hook. Consider a calmer voice for the rest of the script.
- **Reel:** matter-of-fact. Dramatic narration sounds flat.

</details>

Voice IDs and ElevenLabs share links for every voice are in [`voices.json`](skills/prestige-voices/references/voices.json), or run `voices.py show <name>`.

## Generating audio

You don't need this plugin to generate. Open the voice's share link while signed in to ElevenLabs, add it to My Voices, and use it in ElevenLabs Text to Speech like any other voice.

Whether that works depends on your ElevenLabs account. The voice has to be in My Voices, and ElevenLabs says Voice Library voices aren't available through its API on the free tier. Every generation uses your own credits, and the owner of a shared voice can change or withdraw it.

For local generation, the `npx skills` package and this repository include `skills/prestige-voices/scripts/tts.py`. It is outside the marketplace plugin. The helper calls ElevenLabs with the voice you picked:

- It reads your key from the `ELEVENLABS_API_KEY` environment variable, which you set in your own shell. Don't paste keys into a chat.
- `tts.py check --voice <name>` asks ElevenLabs whether your account can see that exact voice. It costs no credits.
- `tts.py add <name>` is a dry run. With your explicit yes and `--confirm`, it adds that catalog voice to My Voices using ElevenLabs' shared-voice endpoint. It generates no audio.
- `tts.py speak ...` does a dry run by default and sends nothing. It only generates, and spends your credits, when you add `--confirm-billable`.
- The default model is `eleven_v4`. A model-specific HTTP 422 rejection permits one announced attempt with `eleven_multilingual_v2`, the API reference default. Other validation errors, denied voices and uncertain network outcomes stop without a retry. It keeps the selected voice.
- If the connection drops after a generation request was sent, it tells you the outcome is unknown so you can check your ElevenLabs history before trying again.
- It never follows redirects with your key, and it strips the key from any error text it shows.
- It refuses to overwrite files unless you pass `--force`, and it saves nothing unless ElevenLabs actually returns audio.

## What runs and where data goes

The catalog and recommendation helpers run offline on your machine. Your agent drafts scripts through its own model provider under that product's data handling. This skill and the marketplace plugin have no backend, analytics or telemetry of their own.

Network requests happen only when you ask for them:

- Preview playback and downloads, and the voice pages, are public files on voicefieldguide.com. That host sees ordinary web requests, as any website would.
- Share links open elevenlabs.io in your browser.
- `tts.py check` sends your key and voice ID to api.elevenlabs.io. `add --confirm` also sends the public sharing owner ID and the voice's display name. `speak --confirm-billable` sends your script and model/settings as well.

The showcase page carries its fonts inline, so it loads nothing from font services. The agent skill and local tools are covered by [PRIVACY.md](PRIVACY.md). The marketplace plugin's policy is [directory-plugin/PRIVACY.md](directory-plugin/PRIVACY.md).

## Limitations

- The previews are fixed samples. Your script, model and settings will sound different, so audition a line of your own before a long render.
- Recommendations come from a hand-written fit table and keyword matching. Treat them as a strong starting point and let your ears decide.
- Not affiliated with or endorsed by ElevenLabs or Anthropic.

## License

The code and text in this repository are MIT licensed (see [LICENSE](LICENSE)). The embedded Instrument Serif and Inter fonts are under the SIL Open Font License (see `skills/prestige-voices/assets/fonts/`). Neither license covers the voices. The voice models are used through ElevenLabs under ElevenLabs' terms and your plan, and the preview audio is linked, not included. See [NOTICE.md](NOTICE.md).

## Development

```
python3 -m unittest discover -s tests
claude plugin validate --strict .
```

The tests run offline against local mock servers. They cover recommendations for distinct jobs, missing keys, denied voice access, refused redirects, dropped connections, the billing gate and output path safety. If you change `voices.json` or the showcase template, regenerate the page with `python3 skills/prestige-voices/scripts/voices.py showcase --out showcase/index.html --force`.

## ChatGPT preparation

[`platforms/chatgpt-gpt/instructions.md`](platforms/chatgpt-gpt/instructions.md) contains the prepared GPT instructions, and [`voices.json`](platforms/chatgpt-gpt/voices.json) is its knowledge file. This version casts voices and writes scripts with public preview and share links. It has no ElevenLabs Action or account connection. Public GPT publication is a separate owner action.
