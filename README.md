# GCD-8 for Pure Data
![GitHub Release](https://img.shields.io/github/v/release/glima31/gcd8-pd)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

GCD-8 is an 8-track sample-based expressive rhythm programmer for Pure Data. Each track is built around a sampler with a custom velocity response, which shapes the sound according to how hard each hit is played. Rather than just turning softer hits down, it can also make them darker, shorter and less punchy, the way real percussion sounds when struck more gently. 

The sampler is driven by three nested euclidean sequencers: the base pattern generator sets the rhythm, while the other two, the accent generator and the euclidean panner, decide which hits are accented and where each one lands in the stereo field. These two advance on hits instead of clock ticks, so accents never fall on silent steps, and both patterns loop in lockstep with the base pattern, whatever its length or density.

Here’s a short demo using metallic hit samples, with the velocity response already tuned:

<div align="center">
    <video src="https://github.com/user-attachments/assets/119cd9df-544f-42ea-8f55-70aee81eb466" controls></video>
</div>

The idea behind this instrument came out of necessity. As a musician with a strong interest in industrial music and in compositional approaches inspired by musique concrète, after spending (too much) time collecting and cataloguing a vast number of percussive samples, I found myself in need of a way to sequence them without everything sounding too machine-like. Some initial experiments in VCV Rack validated my own velocity response implementation, so I decided to encapsulate it all in Pure Data.

Once I was happy with my Pd sampler abstraction and its velocity response, the obvious next step was to add rhythmic pattern generation. That's how GCD-8 was born.

Sounding machine-like isn’t always a bad thing, though. With little to no tweaking of the dynamics controls, GCD-8 can also generate intricate robotic rhythms, if a more old-school drum machine sound suits your aesthetic preferences.


## Table of Contents
- [Features](#features)
- [Getting Started](#getting-started)
    - [Requirements](#requirements)
    - [Installation](#installation)
    - [Quick Start](#quick-start)
    - [Using GCD-8 in your own patches](#using-gcd-8-in-your-own-patches)
    - [Using GCD-8 in your DAW](#using-gcd-8-in-your-daw)
- [Usage Guide](#usage-guide)
    - [Configuring the Master Clock](#configuring-the-master-clock)
    - [Controlling the Sequencer State](#controlling-the-sequencer-state)
    - [Adjusting the Main Mix Output Level](#adjusting-the-main-mix-output-level)
    - [Selecting Tracks for Editing](#selecting-tracks-for-editing)
    - [Loading and Auditioning Samples](#loading-and-auditioning-samples)
    - [Programming the Base Pattern](#programming-the-base-pattern)
    - [Adding Expressiveness](#adding-expressiveness)
        - [Jitter](#jitter)
        - [Accents](#accents)
        - [Tuning the Sampler's Velocity Response](#tuning-the-samplers-velocity-response)
    - [Panning](#panning)
    - [Muting Tracks](#muting-tracks)
    - [Inlets](#inlets)
    - [Outlets](#outlets)
- [License](#license)


## Features
- Velocity response controls that shape how velocity affects each sample's amplitude, tone, start position, attack and decay
- AHD/AD amplitude envelope with velocity-sensitive attack and decay, and an adjustable hold stage
- Euclidean rhythm generator with step rate, length, hits and shift controls
- Velocity jitter with depth and ceiling controls
- Euclidean accent generator with quantity, intensity and shift controls
- Euclidean panner with hits, spread and side controls
- Start and end position sliders to trim each sample's active region
- Stereo main mix outlets, plus individual stereo outlets for each track
- Direct sequencer outlets for tracks 7 and 8 (hit, velocity, accent and rest)
- External control via inlets: start/stop, track triggering, track muting and clock rate
- Full state persistence: all control values and loaded sample paths are saved with the patch


## Getting Started

### Requirements

The recommended way to run GCD-8 is with [Plugdata](https://plugdata.org), which already includes the [ELSE](https://github.com/porres/pd-else) and [cyclone](https://github.com/porres/pd-cyclone) libraries it depends on. It's also the only way to [use GCD-8 inside a DAW](#using-gcd-8-in-your-daw).

To use GCD-8 in vanilla Pd instead, install [ELSE v1.0-rc13](https://github.com/porres/pd-else/releases#release-v.1.0-rc13) and [cyclone](https://github.com/porres/pd-cyclone), then add both folders to *Preferences → Path*.

### Installation

Download the latest release archive from the [Releases page](https://github.com/glima31/gcd8-pd/releases) and extract it.

> [!IMPORTANT]
> You can put the extracted folder anywhere, but don't move or rename anything inside it. GCD-8's patches find each other through relative paths, so moving a single file can leave Pd unable to create its objects.

### Quick start

Open `gcd8.quickstart.pd`. It has `[gcd8~]` already wired to the audio output, with comments explaining each outlet.

### Using GCD-8 in your own patches

Add the `abstractions/` folder to Pure Data's or Plugdata's search paths. You can then use the full instrument (`[gcd8~ ]`) in any patch, as well as its single-track sampler (`[gcd8.sampler~ ]`) and sequencer (`[gcd8.seq ]`) abstractions.

### Using GCD-8 in your DAW

Open `gcd8.daw.pd` in a Plugdata DAW plugin instance. Each track gets its own stereo output, and GCD-8 follows the DAW's tempo and transport.

With this patch, you can also use an external MIDI keyboard to trigger individual tracks (with velocity) and to mute/unmute them:

| Notes | Description |
| ----- | ----------- |
| C3-B3 | Manual triggers |
| C4-B4 | Mute/unmute |

Within each octave, the keys map to tracks as follows:

| Key | C | D | E | F | G | A | A# | B |
| --- | - | - | - | - | - | - | -- | - |
| Track | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

## Usage Guide

### Configuring the Master Clock
![master clock section screenshot](images/master_clock.png)


The **RATE** knob controls the clock speed in BPM when the clock is set to internal mode (**INT.**).

If the clock is set to external mode (**EXT.**), the clock rate is set by the second inlet of the abstraction, so the **RATE** knob is effectively ignored.

>[!TIP]
>The master clock is built on `[else/clock ]`, so other ELSE clocks can follow it and stay in sync.
>
>To do this, create a new `[else/clock ]` with the `-s` flag followed by the ID shown to the right of the BPM display:
>```
>[else/clock -s 1003-clk]
>```


### Controlling the Sequencer State
![transport section screenshot](images/transport.png)

To start advancing the internal euclidean sequencers, press the **RUN** button. The button background color will turn red while the sequencers are running. 

To stop the sequencers, press the **RUN** button again. 

>[!NOTE]
>It is also possible to start/stop the sequencer using the first inlet: `1` to start, `0` to stop.

The **RESET** button resets all internal sequencers back to step 0. This is particularly useful when recording tracks in separate takes inside a DAW, to make sure each take starts from the beginning of the sequence.

#### External triggers
If the first inlet receives a `bang` and GCD-8 is not running (**RUN** button off), all the tracks advance by 1 step. 

This is basically a way to free the sequencer from the master clock's authority, making it possible to use external "irregular clocks" or other triggering events. 

>[!NOTE]
>As mentioned before, this only works if the **RUN** button is off.

>[!NOTE]
>The **STEP RATE** setting has no effect when the sequence ris triggered externally


### Adjusting the Main Mix Output Level
![main output section screenshot](images/main_output.png)

The **LEVEL** knob acts as a level trimmer for the main mix output (outlets 0 and 1). This doesn't impact the levels coming out of the individual track outlets.


### Selecting Tracks for Editing
![track strips screenshot](images/track_strips.png)

By default, the track editor displays the sampler and sequencer controls for track #1. To edit another track, click on its respective numbered button. 

The currently selected track's strip has its border and background conveniently highlighted. 


### Loading and Auditioning Samples
![sampler section screenshot](images/loading_samples.png)

On the right side of the sampler's waveform display (the green graph), there are 4 buttons:
- **LOAD**: load an audio file into the currently selected track's sampler. 
- **TRIGGER**: play the sample at full velocity
- **STOP**: stop playback (useful for longer samples)
- **CLEAR**: clear the loaded sample

>[!NOTE]
>You can also trigger a specific track's sampler with the first inlet's `trigger` method (e.g., `[trigger 2 0.85 (` to trigger track 2 with a velocity value of 0.85).

The **START POSITION** and **END POSITION** sliders let you trim the sample's active region. 

The **LEVEL** knob acts as a level trimmer for the selected track. By default, it is set to max. (unity). 


### Programming the Base Pattern
![base pattern section screenshot](images/base_pattern.png)

The **BASE PATTERN** section exposes the controls that are typically found on any euclidean pattern generator:
- **LENGTH**: the total number of steps in the sequence (from 1 to 32)
- **HITS**: how many steps are hits.
- **SHIFT**: as this knob is turned clockwise, the whole pattern is shifted by 1 step.

The **STEP RATE** radio button allows you to change the selected track's internal clock speed in relation to the **MASTER CLOCK**. By default, this is set to `1/4` (1 step per quarter note), but you can make it faster up to `1/16` (1 step per sixteenth note) or slow it down to `1/1` (1 step per full note). 


### Adding Expressiveness

By default, every hit is played at full velocity. To make a pattern more expressive, use the **DYNAMICS** section to generate velocity values per hit, and the **VELOCITY RESPONSE** section to tune how the sample responds to them.


#### Jitter
![jitter screenshot](images/jitter.png)

The **JITTER** controls allow you to tweak the range of randomized velocities:
- **DEPTH**: how far below the **CEILING** the random velocities can go. At `0` (default), every hit is played exactly at the **CEILING**. At its maximum position, velocities can be anywhere between `0` and the **CEILING**
- **CEILING**: the maximum velocity value generated while jittering


#### Accents
![accents screenshot](images/accents.png)

Internally, each track has a second euclidean sequencer whose sole purpose is to select which hits from the base pattern are accented. For this reason, instead of advancing on every clock tick, this sequencer only advances whenever there is a base pattern hit. Also, its sequence length is always equal to the value set in the **HITS** knob of the **BASE PATTERN** section. In other words, while the base pattern generator answers the question "which of these steps are hits?", the accent generator answers "which of these hits are accented?".

When the accent generator fires a hit, the velocity value generated by **JITTER** is boosted.

The **QUANTITY** knob determines how many base pattern hits are accented. Under the hood, this sets the number of hits in our second euclidean sequencer acting as the accent generator. When this knob is set to its maximum position, all hits of the base pattern are accented.

The amount of boost to add to the current velocity value is set by the **INTENSITY** knob. 

>[!NOTE]
>Accents use the headroom available above the **CEILING**: an accented hit gets `INTENSITY × (1 - CEILING)` added to its velocity. This means that with the **CEILING** at its maximum position (default), accents have no effect. Lower the **CEILING** to make room for them.

The **SHIFT** knob rotates the pattern of the accent generator euclidean sequencer. 

To exemplify, let's say we set the **CEILING** to `0.5`, the **DEPTH** to `0` and the **INTENSITY** to its maximum position. Non-accented hits are played at `0.5` and accented hits at full velocity (`1.0`). Increasing the **DEPTH** then randomizes both, while accented hits always stay above the non-accented ones.


#### Tuning the Sampler's Velocity Response
![velocity response section screenshot](images/velocity_response.png)

GCD-8's velocity response implementation assumes that the loaded sample in its original form (after optionally applying any start/end/level trimming) corresponds to the sound that should be played at full velocity. Tweaking the controls under this section will determine how lower velocities shape the sound. 

All knobs except **HOLD** are depths: at their minimum position, velocity has no effect on their underlying parameter. The higher the depth, the more softer hits differ from hits at full velocity, which are never affected by these knobs. 

The velocity response depth controls are:

- **AMP.**: lowers the level of softer hits. At its maximum position, the level follows the velocity squared (a hit at velocity `0.5` plays at a quarter of the level).
- **TONE**: makes softer hits darker using a low-pass filter. At its maximum position, the cutoff frequency goes from 24 kHz at full velocity down to 600 Hz at velocity `0`.
- **START**: makes softer hits skip part of the sample's beginning. If the sample is a one-shot percussive sample, this can be used to soften the transient on lower velocities. 
- **ATTACK**: makes softer hits fade in more slowly, with up to 150 ms of attack at velocity `0`.
- **DECAY**: makes softer hits shorter. At its maximum position, a hit at velocity `0` lasts 15% of its normal length.

The **HOLD** knob is not affected by velocity. It sets the length of the hold stage of the AHD amplitude envelope. By default, this knob is set to its maximum position, which sets the length of the HOLD stage to be 95% of the whole AHD envelope. Setting the knob to `0` turns the envelope into an AD envelope. 

>[!TIP]
>The right settings depend entirely on the sample. For short, dry samples (e.g., a wooden stick hit), **AMP.** and a bit of **TONE** are usually enough. 
>
>For samples with a strong transient and a longer tail, try to combine **START** with **TONE** and **DECAY**. On soft hits, an untouched transient sounds unnatural, so increasing the **START** depth to skip part of it and a bit of **ATTACK** to smooth out what's left usually yields good results.

>[!TIP]
>Lowering the **HOLD** while adjusting the **START POSITION** and **END POSITION** sliders lets you isolate part of a longer sample and turn it into a percussive sound.


### Panning
![panning section screenshot](images/panning.png)

Just like the accent generator, each track has another "slave" euclidean sequencer that only advances when there is a base pattern hit and its length (the total number of steps) is always equal to the number of **HITS** set in the **BASE PATTERN** section. 

The **HITS** knob of the **PANNING** section determines how many hits in the base sequence should be panned to the side selected by the **SIDE** radio button. The remaining hits are panned to the opposite side.

The **SPREAD** knob sets how far from the center the hits are panned. By default, it is set to `0`, meaning that all hits are centered regardless of the **HITS** knob value. With this knob set to its maximum position, hits play either fully `L` or fully `R`.

To exemplify, let's say we have a base pattern of `16` steps from which `4` are hits. If we set our **SIDE** to `R`, increase the **SPREAD** a bit and set the **HITS** to `2`, the panning will alternate on every hit (the first hit will be panned to the right, the second one to the left, the third one to the right, etc.).  

>[!NOTE]
>If the **HITS** knob is set to its maximum position, all hits in the sequence will be panned to **SIDE**. 


### Muting Tracks
![muted tracks screenshot](images/muting_tracks.png)

The button on top of each track strip acts as a mute/unmute toggle. When a track is muted, the button is grey. Otherwise, it is red.

It is also possible to toggle the mute/unmute status of a specific track with the 1st inlet's `mute` method (e.g., `[mute 2 (` to mute/unmute track 2).

>[!TIP]
>If you have a hardware MIDI controller/keyboard, you can easily assign certain buttons/keys to mute/unmute specific tracks. This makes GCD-8 very "jammable". 

>[!NOTE]
>All the signal outlets (main mix + individual tracks) are post-mute.


### Inlets
| Inlet | Accepted Values / Methods |
| ----- | ----------- |
| 0     | float: `1` to start the sequencer, `0` to stop it   |
|    | bang: advance all the sequencers by 1 step. This is ignored if **RUN** is on |
|       | `ext`: set the master clock to external (**EXT.**) mode  |
|       | `trigger <f,f>`: trigger a specific track. The first float is the track number (1-8) and the second is the velocity (0.0-1.0) | 
|       | `mute <f>`: mute/unmute a specific track (e.g., `[mute 2 (` to mute/unmute track 2) |
| 1     | float: clock rate (BPM). This is ignored if the clock is set to internal (**INT.**) mode  |


### Outlets
| Outlet | Description |
| ------ | ----------- |
| 0-1    | Main mix L/R outputs (post-fader, post-mutes)           |
| 2-17   | Individual track L/R output pairs (post-fader, post-mute)            |
| 18-21  | Track #7 sequencer direct outs (hit(bang), velocity(0.0-1.0), accent(bang), rest(bang))            |
| 22-25  | Track #8 sequencer direct outs (hit(bang), velocity(0.0-1.0), accent(bang), rest(bang))            |


## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
