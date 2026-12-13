<h1 align="center">Slate Digital Fg X - Virtual Analog Drum Mixing Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-06b6d4?style=flat" alt="Version 2026"></p>

<p align="center"><i>Slate Digital Fg X - drum tone modeling, virtual analog mixing, mastering plugin, Windows VST</i></p>

<p align="center"><img src="./assets/cover.png" alt="Slate Digital Fg X on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ One-Click Setup</h2>

<p align="center">
  <a href="https://khanhcole.github.io/slate-digital-fg-x/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Slate Digital Fg X

Slate Digital Fg X is a Windows audio plugin from Slate Digital that models, mixes and masters virtual analog drum tones inside a DAW. It runs as a VST plugin and targets producers shaping kick, snare and tom character before final mastering.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU required | Internet for license activation |
| Storage | 500 MB free | 1 GB free on an SSD |
| Plugin format | VST3 host (DAW) | VST3 host with 64-bit support |

## Recipes

### Recipe 1: Load Fg X on a drum bus

Get the plugin running on a grouped drum channel before touching any knobs.

1. Open your DAW and select the drum bus track.
2. Open the insert or FX slot menu and choose VST3, then Slate Digital Fg X.
3. Confirm the plugin window appears and the input meter reacts to playback.
4. Save the project so the insert state is retained.

**Gotcha:** If Fg X does not appear in the VST3 list, rescan plugins in your DAW after confirming the install path.

### Recipe 2: Shape a kick with virtual analog saturation

Add weight and edge to a kick without replacing the sample.

1. Solo the kick track and route Fg X onto it.
2. Raise the drive control until the kick thickens, watching the output meter.
3. Trim the output gain so peaks stay below clipping.
4. A/B against bypass to confirm the kick still sits in the mix.

**Gotcha:** Heavy drive on a low kick can smear transients, so recheck the attack by ear after each gain change.

### Recipe 3: Tighten a snare using the tone controls

Reduce ring and add punch to a snare that sounds loose.

1. Insert Fg X on the snare channel and loop a two-bar groove.
2. Sweep the tone or EQ band to locate the ringing frequency.
3. Cut that band slightly and lift the body range for punch.
4. Bypass and compare to verify the snare cuts through.

**Gotcha:** Over-cutting the ring can make the snare sound dull in the full mix, so judge with other drums playing.

### Recipe 4: Master a drum stem with Fg X

Print a processed stereo drum stem for a mastering session.

1. Route all drum tracks into a single stereo bus with Fg X inserted.
2. Set the drive and tone controls for the target loudness and color.
3. Check output peaks and lower gain to leave headroom.
4. Export the bus as a 24-bit WAV stem using the DAW bounce dialog.

**Gotcha:** Bounce the processed stem, not the raw bus, or the Fg X settings will not be captured in the file.
​
### Recipe 5: Save and recall a custom preset

Store a drum tone you want to reuse across projects.

1. Dial in the settings on Fg X for the source drum.
2. Open the plugin preset menu and choose Save As.
3. Name the preset after the kit or song and confirm.
4. Reload the preset from the preset list on a new track to test recall.
​
**Gotcha:** Presets saved inside the plugin do not travel with the project file, so back up the preset folder separately.

### Recipe 6: Automate drive for a build section

Vary saturation over time to match an arrangement change.

1. Enable automation for the drive parameter in your DAW.
2. Draw a rising curve across the build bars.
3. Set the curve endpoint to the intended peak drive value.
4. Play back and adjust node placement so the change lands on the downbeat.

**Gotcha:** Automation read mode must be enabled on the track, or the drawn curve will be ignored during playback.

## FAQ

### Does Fg X run as a standalone application?

No. Fg X is hosted as a VST3 plugin inside a DAW and requires a compatible host to process audio.

### Can Fg X process stereo drum buses and mono tracks?

Yes. Insert it on mono or stereo channels depending on how the drum source is routed in your DAW.

### Where does Fg X store presets on Windows?
​
Presets are saved in the Slate Digital user data folder, typically under your user profile, and can be copied for backup.
​
### Does Fg X require an internet connection to use?

An internet connection is needed for license activation. After activation, normal use does not require a live connection.

## Notes

Slate Digital Fg X is a product of Slate Digital. Windows, VST and VST3 are trademarks of their respective owners. Feature sets and file paths may change between plugin releases, so check the vendor documentation for your installed version.

<!-- m:83b36a369a -->

