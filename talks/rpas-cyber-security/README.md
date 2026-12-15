# Cyber Security for Internet-Linked RPAS Operations

A lesson module for RPAS pilots on BVLOS and remote operations where the
command-and-control (C2) link runs over cellular, satellite or the internet.
When that happens the network becomes part of the aircraft, so a cyber event
is analysed as a lost link, a containment failure or a control-station
failure under CARs Part IX and Standard 922.

The lesson compares a proprietary setup (DJI Dock with FlightHub 2) with an
open-source one (ArduPilot with Rpanion-server), and covers:

- the five-hop C2 chain and who secures each hop
- where cyber fits in Part IX, Standard 922 and Transport Canada guidance
- six threats to an internet-linked operation
- MAVLink 2 message structure, signing, and why encryption has to come from
  the transport underneath
- cellular and satellite backhaul, access control, defence in depth and
  configuration control
- incident response, a pre-flight cyber check and a tabletop exercise

21 slides. The instructor notes in `script.md` carry the teaching points,
activities, expected answers and source links for each slide.

## Files

| File | What it is |
|------|-----------|
| `slides.md` | The deck, in Marp Markdown. Its own palette and layout classes live in the `<style>` block on slide 1, layered over the repo theme |
| `script.md` | Instructor notes, one `[SLIDE n]` block per slide. Shown in presenter view (`p`) when served |
| `assets/signal.svg` | The cover graphic |
| `slides.html`, `slides.pdf` | Rendered copies, once built (see below) |

## Build and present

From the root of the repository:

```bash
python3 tools/render_slides.py talks/rpas-cyber-security --serve       # present; p for the notes
python3 tools/render_slides.py talks/rpas-cyber-security               # HTML into build/
python3 tools/render_slides.py talks/rpas-cyber-security --format pdf  # PDF into build/
```

You don't need to do this to publish. The Render slides workflow in
`.github/workflows/` renders this folder's `slides.html` and `slides.pdf`
on GitHub whenever `slides.md`, `script.md` or the assets change on main,
and commits them for GitHub Pages. To render by hand instead, copy
`build/talks/rpas-cyber-security/rpas-cyber-security.html` and `.pdf` into
this folder as `slides.html` and `slides.pdf`.

The fonts (Space Grotesk, IBM Plex Sans, JetBrains Mono) load from Google
Fonts, so present from a machine with internet access or the slides fall
back to system fonts.

## Before each delivery

Check the current consolidated CARs on the Justice Laws site: Part IX was
substantially amended in November 2025, and section numbers cited here
should be confirmed. Vendor features (DJI FlightHub 2, Rpanion-server)
change between releases.

## Sources

The full list is on the last slide, with links in its notes: CARs Part IX,
Standard 922, AC 901-002, AC 903-001, TP 15530, Transport Canada's 2025
summary of changes, the Cyber Centre's ITSAP.00.143, the ArduPilot
MAVLink2 signing page and the mavlink.io developer guide.
