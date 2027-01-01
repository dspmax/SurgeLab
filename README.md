# <img src="assets/trigasurge.svg" alt="" width="40" height="40"> SurgeLab

**Tools for standalone Maschine+ by [trigasurge](https://trigasurge.com/).**

I wanted to bend one note of a chord, send the synth through a hardware pedal and fade in the effect on its own fader. I ended up with [one synth playing through four Maschine Sounds](studio/one-synth-four-sounds.md).

**[Play the MPE demo](https://trigasurge.com/surgelab/midiroute/#mpe)** · [Explore SurgeLab on trigasurge.com](https://trigasurge.com/surgelab/) · [Follow releases](https://github.com/dspmax/SurgeLab/releases.atom)

In the demo, play the chord and drag the bend slider. Switch between **Top note** and **Whole chord** to hear what MIDI Polyphonic Expression (MPE) changes. Your browser generates the sound. No hardware or installation required.

**Available today** · The free Wi-Fi alpha lets you find a project, audition a sample and download a file from Maschine+ with the SD card in place. The plug-ins below are private studio builds.

## [Get Alpha 1](https://github.com/dspmax/SurgeLab/releases/tag/v0.1.0-alpha.1)

| What you want to do | Download |
| --- | --- |
| Browse your Maschine+ over Wi-Fi | [Download the Wi-Fi starter ZIP](https://github.com/dspmax/SurgeLab/releases/download/v0.1.0-alpha.1/Maschwing-Start.zip) |
| Try six-digit pairing and the Tile Drift screensaver offline | [Download the offline preview ZIP](https://github.com/dspmax/SurgeLab/releases/download/v0.1.0-alpha.1/Maschwing-Preview.zip) |

Alpha 1 keeps its original filenames and setup. Existing installations can stay as they are. Extract the whole ZIP and open **START-HERE.html**. Neither download needs desktop Python.

**On hardware** the starter opens a temporary, read-only session using a private link. Use NativeOS 2.4.0, an exFAT card and a computer with OpenSSH. Use trusted private Wi-Fi only. HTTP is unencrypted. Read the setup guide before unlocking Advanced Features. Turn SSH off when finished.

**In the offline preview** you can pair with a simulated instrument or frame your own photo across two displays. No hardware required. The on-device Manager and screensaver installer are still private.

> **Experimental community software. Download and use at your own risk.** Back up your projects and samples first. Data loss, device problems and network exposure are possible. Provided as is, without warranty to the extent permitted by law. Independent of Native Instruments and inMusic. [Read the safety and liability notice](SAFETY.md) before connecting.

## In the studio

[See the four Sounds](https://trigasurge.com/lab/#four-sounds) · [Read the routing notes](studio/one-synth-four-sounds.md) · [What's next](ROADMAP.md)

These links open the studio pages on **trigasurge.com**. Alpha 1 contains the Wi-Fi starter and a separate offline preview. Plug-in downloads will appear under [Releases](https://github.com/dspmax/SurgeLab/releases) when ready.

| Tool | What I use it for |
| --- | --- |
| [MIDIroute](https://trigasurge.com/surgelab/midiroute/) | Play an external synth from an MPE controller and keep each finger's expression on its own channel. |
| [USBroute](https://trigasurge.com/surgelab/usbroute/) | Share a stereo USB return across several Sounds or send a mix to a hardware sampler. |
| [USBinsert](https://trigasurge.com/surgelab/usbinsert/) | Send one Sound through a hardware effect, align the return and blend it back in. |
| [SPOoOL FX](https://trigasurge.com/surgelab/spoool-fx/) | Grab a phrase I just played from a rolling audio recording, trim it and make a loop. |
| [SPOoOL MIDI](https://trigasurge.com/surgelab/spoool-midi/) | Capture a MIDI performance and try variations before keeping a Pattern. |
| [Master](https://trigasurge.com/surgelab/master/) | Compare EQ against a reference and watch loudness and peaks while finishing a mix. |
| [MAD](https://trigasurge.com/surgelab/mad/) | Blend distortion and wavefolding under a clean part. |
| [MISO](https://trigasurge.com/surgelab/miso/) | Play SoundFont instruments from the pads. |
| [Extend](https://trigasurge.com/surgelab/extend/) | Put meters and touch controls on an Android tablet. |

Looking for the [Wi-Fi Manager](https://trigasurge.com/surgelab/wi-fi-manager/)? Start with [Alpha 1](https://github.com/dspmax/SurgeLab/releases/tag/v0.1.0-alpha.1) above. The rest of this README covers the public browser project.

## Explore the developer build

The rest of this page describes the development source on `main`. For the exact Alpha 1 source, use the [release tag](https://github.com/dspmax/SurgeLab/tree/v0.1.0-alpha.1).

**[Download the source ZIP](https://github.com/dspmax/SurgeLab/archive/refs/heads/main.zip)** · [Make a library view](EXTENDING.md) · [Device setup](device/README.md) · [Roadmap](ROADMAP.md)

1. Extract the source ZIP. Open **web/index.html** directly on a computer. The demo generates its own sounds. You can leave your Maschine+ off.
2. Click **Views → Drum hits**. Preview a kick, pick a snare, check both and choose **Review**. Download a ZIP with the original library folder names.
3. To try a community-style filter, import [liquid-drums.json](examples/views/liquid-drums.json) under **Views**. These JSON definitions filter existing results in your browser. [See the format and examples](EXTENDING.md).
4. For a real instrument, read the [device guide](device/README.md) first. Only startup, browsing and a single file download were confirmed on the earlier hardware build. The new features still need independent testing.

## Local development

Run from the extracted folder with Python 3.11+ and Node.js 20+. Use `python3` where applicable. The demo itself needs only a browser.

```sh
python -I -B tools/dev.py check
python -I -B tools/dev.py build
python -I -B tools/dev.py preview
```

Build writes **build/SurgeLab-Demo.html** and **build/SurgeLab-Source.zip**. Preview serves test data on this computer with the device HTTP handler. Use **End session** when finished.

**Licensing is pending.** We're collecting workflow ideas and test reports. Please hold code submissions and redistribution for now. [How to help](CONTRIBUTING.md).

## Find a sound and take it with you

Open [web/index.html](web/index.html) from a downloaded copy. Search for **kick**. Preview the matches and star the ones you like. Check files from different folders, choose **Review** and download a ZIP that keeps the library folders and filenames. Try **Utilities → Tile Drift** with a wide photo to preview a self-solving puzzle on both displays.

**Project handoff** compares two saved folders or one device project folder and a computer copy. It reports identical, different and one-sided files and packages a selected version with its folder structure. Follow the [handoff guide](device/README.md#project-handoff-over-wi-fi) before relying on a copy. The instrument remains read-only.

The device browser focuses on library utilities. The standalone sequencer remains in the offline demo under **Offline experiments**. It cannot send a pattern to a Maschine project.

[Roadmap and contribution ideas](ROADMAP.md) · [Device quick start](device/README.md) · [Offline checks](AGENTS.md)

## Developer options

- **Contributors** can open [web/index.html](web/index.html) locally after downloading the repository. The offline demo generates its own WAV files and simulates uploads in memory. See [SIMULATOR.md](SIMULATOR.md) for the planned virtual panel and [AGENTS.md](AGENTS.md) for tests and handoff instructions.
- **Device-hosted browser** is an [experimental read-only service](device/README.md) on port 8765. Search approved music folders, preview WAVs and download files from a phone or laptop on trusted private Wi-Fi. Requires an SSH launch. Add `--mirror` to opt in to dual-screen snapshots via NI MCP. Leave MCP off for ordinary browsing.
- **Windows users** can continue using the original SSH bridge below for verified downloads and experimental MCP Live View.

## Why SurgeLab

I wanted to grab a sample from my Maschine+ without pulling the SD card or going into USB Storage mode. After a few card repairs, even copying a single WAV felt like a gamble. That’s [how this project started](announcements/2026-12-28-maschwing-is-now-surgelab.md).

The bigger idea is one place to work with your music, see what's on both displays and find extensions that other musicians have actually tried. If three people want a better sample browser, let's give them a shared one to improve.

**Hardware testing has started.** A tester confirmed browsing and a file download on a physical Maschine+ using both the Windows bridge and the separate [device-hosted browser](device/README.md#hardware-test). Keep a backup of your music.

| Area | In this prototype | Next |
| --- | --- | --- |
| Files | Browse exFAT folders, preview WAVs on the PC and verify individual downloads with SHA-256 | [Upload a WAV without overwriting anything](https://github.com/dspmax/SurgeLab/issues/1) |
| Live View | Capture both screens via MCP, refresh on demand or every two seconds, optionally control playback | [Measure lag and audio impact](https://github.com/dspmax/SurgeLab/issues/2) |
| Community | [Catalog format and review process](catalog/README.md) for VST plug-ins, Lua scripts and tools | [Propose a first listing](https://github.com/dspmax/SurgeLab/issues/3) |

Hardware uploads, deleting files and installing extensions are outside this build. Live View takes snapshots. It does not stream audio. A project file alone does not include its referenced samples.

## SurgeLab for Windows

The Windows launcher on `main` is now **surgelab.py**. If you use a shortcut or script with a fresh checkout, update its filename. The published Alpha 1 ZIPs are unchanged.

Use Python 3.11 or newer with the Windows OpenSSH client. The device check currently accepts **NativeOS 2.4.0** with an exFAT SD card. Leave USB Storage mode off. No extra Python packages are required.

1. Read [NI's Maschine Plus Lab guide](https://docs.native-instruments.com/online-guides/maschine-plus-manual/en/maschine-plus-lab) and the device's `/AGENTS.md`. Use a trusted private network. Enable SSH only if comfortable with root access. Verify the device's SSH key before trusting it. The app requires an existing trusted entry for `maschine-plus.local` and refuses changed keys.
2. Download and inspect [surgelab.py](surgelab.py). From PowerShell in its folder, run the following. The first command works offline.

```powershell
python -I -B .\surgelab.py --self-test
python -I -B .\surgelab.py
```

3. Enter the device password at the SSH prompt only. A browser tab opens on your PC. Keep the full local URL private. Try a short WAV you can afford to lose. Downloads go to a new folder under `Downloads\Maschine-M01`. The limit is 64 MiB per supported file and 5,000 entries per folder.
4. For **Live View**, turn on MCP Server on Maschine+ and select the tab. **NI's MCP server has no password. Anyone on the network can control the device while it is enabled.** Switch it off when finished. Play and Stop require launching with `--transport` and pressing a button. Check playback on the hardware if a command times out.
5. Click **Disconnect** and disable device services you no longer need. Disconnecting does not stop playback or turn off SSH or MCP.

The browser listens on the PC's loopback interface. One short-lived Python process runs on the device over SSH. Inspect that code offline with `--preview`. SD access is read-only in this prototype. The optional NI discoveries scan saves matching documentation and exported script references in the existing Surveys folder under Downloads on your PC. Keep those reports private.

## Join in

Musicians can [report a hardware test](https://github.com/dspmax/SurgeLab/issues/new?template=hardware.md). Developers can [pick an open issue](https://github.com/dspmax/SurgeLab/issues) or [propose an extension](https://github.com/dspmax/SurgeLab/issues/new?template=extension.md). Start with [how we review changes](CONTRIBUTING.md). Share the exact release and firmware you tested, including what broke.

## Acknowledgments

Thanks to Charles Vestal and the [Schwung community](https://github.com/charlesvestal/schwung) for the early inspiration. SurgeLab is an independent project by trigasurge, unaffiliated with Schwung, Native Instruments, inMusic or Ableton.
