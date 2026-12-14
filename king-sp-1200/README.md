# KING SP-1200

KING SP-1200 by The Disk King: Inspired by the E-mu SP-1200, the original 1987 12-bit sampling drum machine. An instrument plugin for Akai MPC standalone hardware. Not affiliated with E-mu.

**Version 1.0.0. For Gen 1 and Gen 2 MPCs. Tested on Gen 2 (Akai MPC Live III), MPC OS 3.10.1.**

To sample, also get **[KING SP-1200 Sampler](../king-sp-1200-sampler/)** (a small effect that brings the MPC's audio input to the SP).

## Download

[![Total downloads](https://mpcplugins.github.io/downloads/king-sp-1200.svg)](https://mpcplugins.github.io/p/king-sp-1200/)

**Gen 1** (32-bit): MPC Live, Live II, One, One+, X, Key 61, Key 37, Force

[![Download KING SP-1200 1.0.0 for Gen 1](../assets/download-button.png)](https://github.com/mpcplugins/community-plugins/releases/download/king-sp-1200-v1.0.0/KING-SP-1200-1.0.0-mpc-armv7.zip)

**Gen 2** (64-bit): MPC Live III, XL

[![Download KING SP-1200 1.0.0 for Gen 2](../assets/download-button.png)](https://github.com/mpcplugins/community-plugins/releases/download/king-sp-1200-v1.0.0/KING-SP-1200-1.0.0-mpc-aarch64.zip)

[![Get updates with MPC Plugins Manager](../assets/updates-button.png)](https://mpcplugins.github.io/p/mpc-plugins-manager/)

**Get updates automatically:** a zip you download by hand never updates itself. Install **[MPC Plugins Manager](https://mpcplugins.github.io/p/mpc-plugins-manager/)** once on your MPC: it shows when a new version of KING SP-1200 is out and installs it in one tap.

**By hand, step by step:**
1. Click the **DOWNLOAD** button for your MPC above. The zip lands in your **Downloads** folder.
2. Unzip it. On Windows: right-click the file, then **Extract All**. On a Mac: double-click it.
3. Connect your MPC to the computer with its USB cable and switch it to **Computer Mode**, so its **internal drive** shows up on the computer.
4. On the MPC's internal drive, open the folder **VST2 Plugins** (make it if it is not there).
5. Copy the folder **The Disk King - VST - KING SP-1200** from the unzipped files into **VST2 Plugins**.
6. On the MPC: **Preferences → Enhancements (Beta)** → turn on **Enable Enhancements** and **External Plugin Support** (needs MPC OS 3.10.1 or later). Restart the MPC.
7. Add a **Plugin track** and pick **KING SP-1200**.

![KING SP-1200](king-sp-1200.png)

## Screens

| | |
|---|---|
| ![The whole machine](screens/01-main.png) | ![Optional LCD style: Blue (pick it in Settings, tap the King Systems nameplate). Green is the default.](screens/02-lcd-blue.png) |
| ![Tap a function list to read it](screens/03-setup-list.png) | |

## New to the SP-1200?

The KING SP-1200 works like the 1987 machine, so the original manual teaches it key by key:

- [SP-1200 Owner's Manual (E-mu, 1987)](https://issuu.com/beatcreators/docs/sp1200_user_manual): the original manual.
- [Rossum Electro-Music documentation](https://rossum-electro.com/support/documentation): the SP-1200 manual and
  QuickStart guide for the 2021 reissue (the same panel and functions).

The three guides below cover what is different on the MPC: sampling, disks and songs.

## How to sample

The MPC gives an instrument plugin no audio input, so a small helper effect, KING SP-1200 Sampler, listens for it.
Install both plugins (they come in the same download).

1. Load KING SP-1200 on a plugin track.
2. Make an audio track, set its input to where your sound comes in (Input 1/2, a turntable, a phone), and turn input
   monitoring on so you hear it.
3. Put KING SP-1200 Sampler on that audio track as an insert effect.
4. On the SP, press SAMPLE. The LCD shows the VU meter. Play your sound: the meter moves. If it says
   "No Sampler fx", the Sampler is not loaded or its track is not monitoring.
5. Set the level: turn the SAMPLE LEVEL knob, or press 3 for +00 / +20 / +40 dB (use +20 or +40 for quiet sources).
   Keep the peaks just under the top of the meter.
6. Press 2 and tap a pad to choose where the sample goes (it picks the next empty pad on its own).
7. Press 7 to Arm. Sampling starts when the sound goes over the threshold (4 sets it with Slider 1), and stops at
   the sample length (5, Slider 1, up to 2.5 seconds). Press 8 instead to start right now (Force).
8. The LCD says "Sample is good" (or "Sample Overload": lower the level and press 6 to sample again).
   Tap the pad: there is your sample, 12-bit at 26,040 Hz like the original.

Trim it with SET-UP 19 (Loop/Truncate), tune it with the sliders, and save it with DISK 2.

## How disks work

The original saved to 3.5" floppies. Here, each "floppy" is a folder on your MPC drive:

```
KING SP-1200 Disks/
    Disk 01/    <- disk 01
    Disk 02/    <- disk 02 ... up to Disk 99
```

- The plugin makes "KING SP-1200 Disks/Disk 01" on the MPC's internal drive the first time you press DISK.
  It also finds that folder on an SSD, SD card or USB stick that is plugged in.
- In DISK, the arrows pick the disk number. A disk with nothing on it says "Disk NN is empty". That is the
  "insert a diskette" of the original: pick another disk, or put files in that folder.
- What is on a disk:
  - Sounds: one WAV file per pad. A file named "A1 Kick.wav" loads onto pad A1, "B3 Snare.wav" onto B3; any other
    WAV fills the next empty pad. Any WAV works (any rate, mono or stereo): it is turned into 12-bit 26 kHz on load.
  - Sequences: all 100 segments and 100 songs are in one file, "sequences.sp12".
- Save: DISK 2 saves the 32 sounds, DISK 1 saves the sequences (9 = Yes).
- Load: DISK 5 loads all sounds, 6 one sound onto a pad you pick, 3 the sequences, 4 one segment into another
  number, 0 everything (sounds and sequences). 8 and 7 list what is on the disk.
- To use your own sounds: copy WAVs into a disk folder with the MPC's browser or a computer, then DISK 5.
- Your work is also saved with the MPC project, so you only need disks to move kits and beats between projects.

## What it does

- 12-bit sound at 26,040 samples a second, 10 seconds of memory, no sound longer than 2.5 seconds, 32 sounds in banks A-D.
- 8 channels, one voice each, with the original filters: 1-2 dynamic, 3-6 fixed, 7-8 none. Outputs 1-2 = mix, 3-18 = channels 1-8.
- MPC pads play notes 37-68 (A1-D8). Q-Links 1-8 move the faders.
- **Sequencer:** 100 segments with Auto Correct (down to HiRes), swing, metronome, step program, copy / append, real-time erase, TAP/REPEAT rolls, 5000 notes.
- **Songs:** 100 songs, each with its own tempo: repeats, links, sub-songs, mix changes, accelerando / ritardando, trigger steps.
- **Sampling** with KING SP-1200 Sampler: VU meter, +00/+20/+40 dB, threshold, length, arm, force.
- **Disks:** sounds and sequences, 99 disks (folders) on any MPC drive.
- Set-up 11-23, the Specials, Sync to the MPC's PLAY / STOP and tempo, tap tempo.
- Tap a printed function list to read it large. Tap the King Systems nameplate for Settings.
- Not possible on the MPC: SMPTE, the trigger and click jacks, MIDI sample dumps.

Provided as is, with no warranty. Use at your own risk; The Disk King is not responsible in any way for any loss or damage.
