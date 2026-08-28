# GuideGen — Automatic Cue Guide Clips for Ableton Live

Stop manually placing count-in and cue clips before every section of your arrangement. GuideGen is a standalone macOS app that talks directly to Ableton Live and automatically drops a guide clip one bar before each of your song's markers within seconds — Intro, Verse, Chorus, Bridge, Outro, and more — triggering any Cue Guide Rack.

Built for live performers, playback engineers, and anyone running arrangements in Ableton Live.

## How it works

1. Load a Cue Guide Rack onto a MIDI track — use PBT Music's Cue Guide Rack (available separately), or build your own custom Drum Rack with pads named after your song sections (Intro, Verse, Chorus, Bridge...). A custom rack means you can use cues in any language, voice, or style you want.
2. Add markers/locators to your Ableton arrangement using those same section names.
3. Open GuideGen and hit **Scan Markers** — it reads your session over a local connection and matches each marker name against your Cue Guide Rack's pad names.
4. Review the preview list, uncheck anything you don't want.
5. Hit **Insert Guide Clips** — GuideGen drops a 1-bar clip exactly one bar ahead of each matching marker, triggering the matched pad.

## Features

- **Automatic section matching** — recognizes common section-name keywords (verse, chorus, bridge, intro, outro, interlude, build, break, tag, and more) — including numbered variations like "Chorus 2".
- **Works with PBT Music's Cue Guide Rack or any custom rack** — use the ready-made PBT Music Cue Guide Rack (sold separately), or build your own with pads named after your sections. Custom racks let you use cue call-outs in different languages, voices, or sound styles.
- **Triggers your own sounds** — the guide clip plays whatever sample/instrument is loaded on the matched Drum Rack pad.
- **Optional count-in numbers** — numbered pads (e.g. Chorus, 2, 3, 4) get layered into the clip automatically when "Include count" is enabled.
- **Range control** — run it across the whole song or a specific bar range.
- **Time-signature aware** — clip timing automatically adjusts to your session's time signature.
- **Non-destructive preview** — see exactly what will be inserted and where before committing anything.
- **Idempotent** — safe to re-run; won't duplicate clips that already exist.

## Requirements

- macOS (Apple Silicon or Intel)
- Ableton Live (any edition with Remote Script / Control Surface support)
- Internet connection for one-time license activation

## What's included

- GuideGen.app
- Bundled MIDI Remote Script (installed automatically from within the app)
- `instructions.txt` — full setup walkthrough

## License

Each purchase includes activation on up to 2 machines. Licensing is handled automatically in-app.

Get GuideGen: <https://pbtechmusic.com/b/lqvr7>
