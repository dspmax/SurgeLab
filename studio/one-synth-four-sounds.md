# One synth, four Sounds on standalone Maschine+

[SurgeLab](../README.md) · [See the setup on trigasurge.com](https://trigasurge.com/lab/#four-sounds) · [Play the bend demo](https://trigasurge.com/surgelab/midiroute/#mpe)

I wanted to keep the attack of a clean synth, let the reverb ring out and bring in a hardware pedal without sending my drums through it. The useful trick was to play the synth once and split the audio on the way back.

## Where the notes and audio go

```mermaid
flowchart TD
    keys["QuNexus"] -->|MPE via MIDIroute| synth["PreenFM3 · Chimera"]
    synth -->|Stereo USB audio| feed["USBroute · shared return"]
    feed --> clean["01 · Clean"]
    feed --> space["02 · Raum"]
    feed --> pedal["03 · USBinsert"]
    feed --> drive["04 · MAD"]
    pedal <-->|USB audio| h90["Eventide H90"]
    classDef midi fill:#123471,stroke:#74b8ff,color:#ffffff
    classDef audio fill:#783207,stroke:#ffab55,color:#ffffff
    class keys,synth midi
    class feed,clean,space,pedal,drive,h90 audio
```

The QuNexus and Chimera used matching MPE zones. MIDIroute carried the notes and expression to the external synth. USBroute on each Sound received the same stereo performance. My ZOOM LiveTrak L6max stayed selected as Maschine's main audio interface.

| Sound | What to listen for |
| --- | --- |
| **01 · Clean** | Start here. Keep the attack clear as the other faders come up. |
| **02 · Raum** | Let go of a note and listen to the tail on this fader. |
| **03 · USBinsert** | Bring in the H90. Start with a dry preset and a short note to check the timing against the clean Sound. |
| **04 · MAD** | Fade in distortion underneath the original pitch and attack. |

**One MIDI route was enough.** Sending the same notes to the synth from each Sound could trigger it four times. Sharing the returning audio let each Sound process the same performance independently.

The [browser demo](https://trigasurge.com/surgelab/midiroute/#mpe) lets you compare bending one note with bending the entire chord. It generates its own tones. On hardware the external synth handles the per-note expression. I'm testing native Pattern recording and replay separately.

## A second experiment with virtual MIDI

On the same standalone unit I tested a different question. Could a Pattern play a bass part on another pad while leaving the source notes alone?

1. Sound 15 sent two notes on channel 1 through the **SurgeLab 1** output.
2. The test route moved them down two octaves and snapped them to C major.
3. Sound 16 received **SurgeLab 2** on channel 1 with MIDI Thru off. Its Massive meter rose when the route was active. The sender counted two note-ons and two note-offs.

A later MIDI Manager build exposed three numbered pairs. Maschine listed all three inputs and all three outputs with their switches off. **Listed, enabled and playing are three different checks.** If a port appears in Settings but is missing from a Sound, check the direction and its enable switch first.

[Octobird's MidiPatch field notes](https://github.com/octobird808/MaschinePlusLab/blob/560bbe9277a2e40c798c56d4e5f3556dfec4bac6/MIDIPATCH.md) helped me investigate why virtual inputs can show up in Linux before Maschine sees them. The [recording and focus tests](https://github.com/octobird808/MaschinePlusLab/blob/main/MIDI.md) raise the next question. Can I keep playing a synth while recording drums in another Group without capturing extra notes or moving focus?

## What still needs work

These were separate tests on Maschine+ running NativeOS 2.4.0. I heard occasional pops on the USB return and saw interruptions during some pedal preset changes. I'm still checking where they originate. Project recall, reconnects and behavior on other rigs need more testing.

The plug-ins are private studio builds. [Alpha 1](https://github.com/dspmax/SurgeLab/releases/tag/v0.1.0-alpha.1) covers the Wi-Fi companion. [Follow the releases](https://github.com/dspmax/SurgeLab/releases) for downloads.

**What would you put on the fourth Sound?** [Tell me about your setup](https://trigasurge.com/collaborate/). A controller, a destination and the part of the performance you want to keep are enough.

— Serge at [trigasurge](https://trigasurge.com/)
