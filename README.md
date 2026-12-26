# LEOPOLD VIII — Music Composer

**LEOPOLD VIII - Music Composer** turns a musician's storyline, hummed melody, or recorded guitar/instrument sketch into **separated, editable multi-track MIDI (Type 1) and MusicXML**. You get real sheet music and DAW tracks ready for your own virtual instruments, sample libraries, and mixing workflow.

Flat song generators in the Suno style output a baked stereo mix. That mix is hard to edit, re-orchestrate, or play through your own studio instruments. Leopold writes the parts: named tracks, chord markers, dynamics, and a score you can open, rewrite, and re-voice.

The project grew out of Patrick Kimbrell's real studio workflow composing full multi-track instrumental releases with his Grok-powered composer bot **Leopold**. It is powered by **xAI's Grok API (`grok-4.20`)** paired with a deterministic musical validation and export engine.

This repository is the public showcase: workbench screenshots, DAW notes, and three live Grok-composed scores you can download and audition.

## Phase 1 Workbench Preview

The Phase 1 local workbench takes a storyline, mood, ensemble, key, tempo, and optional MIDI melody seed, then returns auditionable MIDI and MusicXML plus a plain-English validation report.

![LEOPOLD VIII Phase 1 Workbench](docs/phase1-workbench.png)

## Live Grok-Composed Samples

These three compositions were generated end-to-end with `grok-4.20-0309-non-reasoning`. Each file passed every deterministic guardrail (`OK: true`).

| Sample | Title | Key | Tempo | Bars | Tracks | Notes | Files |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **01 — Cinematic Orchestral** | *Lantern on the Road* | D major | 72 BPM | 60 | 11 | 419 | [`.mid`](samples/01-cinematic-orchestral/01-cinematic-orchestral.mid) · [`.musicxml`](samples/01-cinematic-orchestral/01-cinematic-orchestral.musicxml) · [`report.txt`](samples/01-cinematic-orchestral/report.txt) |
| **02 — Blues Shuffle** | *River Street Shuffle* | E major | 72 BPM | 56 | 6 | 638 | [`.mid`](samples/02-blues-shuffle/02-blues-shuffle.mid) · [`.musicxml`](samples/02-blues-shuffle/02-blues-shuffle.musicxml) · [`report.txt`](samples/02-blues-shuffle/report.txt) |
| **03 — Celtic Folk Air** | *Harbour Light Through Fog* | A minor | 72 BPM | 54 | 5 | 430 | [`.mid`](samples/03-celtic-folk-air/03-celtic-folk-air.mid) · [`.musicxml`](samples/03-celtic-folk-air/03-celtic-folk-air.musicxml) · [`report.txt`](samples/03-celtic-folk-air/report.txt) |

Download a `.mid` file and drag it straight into your DAW, or open the `.musicxml` in MuseScore, Dorico, or Sibelius. Every track, chord marker, and dynamic curve is there to inspect, mute, re-voice, or rewrite.

## Deterministic Musical Guardrails

Grok writes the musical idea. A deterministic engine then checks and repairs the MIDI so the files are playable on real instruments. Each sample's `report.txt` records the same class of post-generation work:

- **Playable range and shrill-note control.** Notes are clamped into each instrument's playable range, and high notes that would scream are velocity-capped. In *Harbour Light Through Fog*, Low Whistle and Fiddle both received range clamps, and high Low Whistle notes were velocity-capped.
- **Breath hygiene on winds, brass, and harmonica.** Over-long holds are shortened and natural breath gaps are inserted so Flute, Oboe, French Horn, Harmonica, and Low Whistle can actually phrase.
- **Merged same-pitch bar-line re-strikes.** Bass and orchestral low strings keep a continuous line instead of restarting the same pitch at every bar line. *Lantern on the Road* merged those re-strikes on Cellos and Double Bass; *River Street Shuffle* did the same on Bass.
- **Expressive curves and light humanization.** Sparse CC1 (dynamics) and CC11 (expression) phrase curves are written across the arrangement, with one light deterministic humanization pass. Bass and drums stay tighter than the melodic parts.
- **Gentle 3-bar ritardando** into the final downbeat, so the ending lands instead of stopping cold.
- **DAW-portable MIDI Type 1.** Tracks are normalized, GM programs are assigned, section markers follow the form, and a muted reference `Chords` track carries the progression for sketching.

Default melodic and short-note lengths are applied as part of the same pass. The reports list every fix that ran on that composition.

## DAW & Sample Library Compatibility

Standard MIDI Type 1 and MusicXML open in **Musio Complete**, **Flowave**, **ACE Studio**, Logic Pro, GarageBand, Reaper, Cubase, Ableton Live, MuseScore, Dorico, and Sibelius.

![DAW Quick-Start Guide](docs/daw-quickstart.png)

Typical first steps:

- **Musio Complete:** Drag the `.mid` onto a new empty project and assign Musio Complete instruments with true legato to any silent track. Keep the muted `Chords` track muted unless you want a piano sketch.
- **Flowave:** Open a new session, import the Type 1 MIDI, and map each named track to a Flowave instrument. Section markers follow the score form.
- **ACE Studio:** Create a new project, import the MIDI, and place section names on the marker track. Solo winds stay monophonic; give chords to keys or strings.
- **Logic Pro / GarageBand / Reaper / Cubase / Ableton Live:** Import the MIDI, keep one instrument per track, and load your own sample libraries. GM programs are a preview map.
- **MuseScore / Dorico / Sibelius:** Open the `.musicxml` for rehearsal marks, chord symbols, and printable parts.

## Roadmap

- **Phase 1 (Complete):** Grok-powered multi-genre composition API (`POST /api/compose`, `POST /api/revise`, `GET /api/catalog`), deterministic MIDI Type 1 / MusicXML exporter with 6 musical guardrails, local workbench, and live 3-genre verification.
- **V1 (Upcoming iOS & macOS App Store Release):** Native Apple app (`LEOPOLD VIII - Music Composer`) supporting storyline prompts, hummed melodies, and audio/MIDI sketch imports across 10 ensemble categories, with non-expiring Song Credit Packs and an optional capped monthly tier.
- **V2 (Zero-Setup macOS Companion):** Automates the tedious technical DAW setup — opening Flowave, Musio Complete, or ACE Studio, creating tracks, loading instruments, and importing the multi-track MIDI — while keeping the musician in full creative control of every note, tone, and mix decision.

## Creator & Live Catalog

Built by **Patrick Kimbrell** (`@pwkimbrell`).

- X / Full Composition Articles: [https://x.com/pwkimbrell](https://x.com/pwkimbrell)
- Website: [https://pwkimbrell.com](https://pwkimbrell.com)
- YouTube: [https://youtube.com/@pwkimbrell](https://youtube.com/@pwkimbrell)
- Pond5: [https://www.pond5.com/artist/pwkimbrell?ref=pwkimbrell](https://www.pond5.com/artist/pwkimbrell?ref=pwkimbrell)

## Copyright & Ownership

Musicians retain creative control over their exported MIDI and MusicXML files. You are responsible for ensuring that any user-supplied melodies, audio sketches, or other source material do not infringe third-party copyrights.
