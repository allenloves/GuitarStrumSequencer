# Guitar Strum Sequencer

Hold down any chord on your keyboard and let Guitar Strum Sequencer turn it into a lively, realistic guitar strumming pattern — no guitarist needed. It figures out how a real guitar would voice your chord, then strums it string by string with natural timing and feel. Perfect for singer-songwriters, producers, and anyone who wants instant acoustic (or electric) guitar rhythms in their DAW.

Available as **AU**, **VST3**, and **Standalone** on macOS and Windows.

![Screenshot](screenshot.png)

## Features

- **16-Step Sequencer** — Per-step velocity and direction control (Down / Up / Rest) with adjustable subdivision (8th / 16th notes)
- **Guitar Voicing Engine** — Revoices keyboard chords into playable guitar fingerings across 6 strings
  - Exhaustive search with scoring system (pitch coverage, root in bass, fret span, open strings, etc.)
  - Automatic position tracking with proximity-based search
  - 5 tunings: Standard, Drop D, Open G, DADGAD, Half Step Down
  - Capo support (0–12)
  - Configurable fret span, max fret, and search range
  - CC-based position override
- **Fretboard Chord Diagram** — Real-time display of the current voicing on a guitar fretboard
  - Finger numbers (1–4) shown inside dots
  - Capo bar indicator with physical fret labels
  - Adaptive fret range that frames the chord cleanly
- **Strum Speed** — Adjustable inter-string delay (5–50 ms)
- **Humanize** — Velocity variation, per-note timing jitter, and global step timing offset
- **Multi-Channel Output** — Optional per-string MIDI channel assignment (for multi-sample guitar libraries)
- **Logic Pro Compatible** — Handles late MIDI delivery and CC#120 when track is selected

## Installation

### Pre-built

Download the latest release from the [Releases page](https://github.com/allenloves/GuitarStrumSequencer/releases) — available for macOS (AU + VST3 + Standalone) and Windows (VST3).

Copy the plugins to your system plugin directories and rescan in your DAW.

### Build from Source

Requirements: CMake, C++17 compiler (Xcode CLT on macOS)

```bash
# Clone JUCE into the project directory
git clone --depth 1 https://github.com/juce-framework/JUCE.git

# Build
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Built plugins will be in `build/GuitarStrumSequencer_artefacts/Release/`.

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Subdivision | 8th / 16th | 8th | Step grid resolution |
| Strum Speed | 5–50 ms | 8 | Delay between each string |
| Humanize | 0–100% | 0 | Velocity and timing randomization |
| Guitar Voicing | on/off | on | Enable chord revoicing |
| Tuning | 5 options | Standard | Guitar tuning |
| Capo | 0–12 | 0 | Capo fret position |
| Position | 0–12 | 0 | Starting fret position for voicing search |
| Max Fret | 5–15 | 12 | Highest fret to consider |
| Fret Span | 3–5 | 4 | Max fret stretch for a voicing |
| Prefer Open Strings | on/off | on | Bonus score for open strings |
| Position CC | CC 85–106 | CC 85 | MIDI CC for real-time position override |
| Search Range | 2–7 | 5 | Fret positions to search around current position |
| Multi-Channel | on/off | off | Assign each string to a separate MIDI channel |
| Steps 1–16 | 0–127 | pattern | Per-step velocity (0 = silent/ghost) |

## Usage

1. Insert as a **MIDI FX** plugin on an instrument track
2. Hold a chord on your MIDI controller or piano roll
3. Press play — the sequencer will strum the chord following the step pattern
4. Adjust step velocities by dragging the bars in the GUI
5. Enable **Guitar Voicing** for realistic fingerings instead of raw keyboard notes

## License

The source code in this repository is licensed under the [MIT License](LICENSE).

Builds link against the [JUCE](https://github.com/juce-framework/JUCE) framework,
which is not covered by that licence. JUCE 8 is dual-licensed under the
[AGPLv3](https://www.gnu.org/licenses/agpl-3.0.en.html) and a
[commercial JUCE licence](https://juce.com/legal/juce-8-licence/); the binaries
distributed here are built under the AGPLv3 option. If you build and distribute
your own version, the JUCE terms apply to you independently of the MIT licence
above.
