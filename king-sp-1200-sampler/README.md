# KING SP-1200 Sampler

KING SP-1200 Sampler by The Disk King: Inspired by the E-mu SP-1200. The audio input of the **[KING SP-1200](../king-sp-1200/)**. Not affiliated with E-mu.

An MPC instrument plugin gets no audio input, so this small effect listens for it. Put it on an audio track, and do all the sampling on the KING SP-1200's own panel, like the original: VU meter, +00/+20/+40 dB, threshold, length, arm and force. Takes are filtered and stored at 26,040 Hz, 12 bits.

**Version 1.0.0. For Gen 1 and Gen 2 MPCs. Tested on Gen 2 (Akai MPC Live III), MPC OS 3.10.1. Needs KING SP-1200 1.0.0 or later.**

## Download

[![Total downloads](https://mpcplugins.github.io/downloads/king-sp-1200-sampler.svg)](https://mpcplugins.github.io/p/king-sp-1200-sampler/)

**Gen 1** (32-bit): MPC Live, Live II, One, One+, X, Key 61, Key 37, Force

[![Download KING SP-1200 Sampler 1.0.0 for Gen 1](../assets/download-button.png)](https://github.com/mpcplugins/community-plugins/releases/download/king-sp-1200-sampler-v1.0.0/KING-SP-1200-Sampler-1.0.0-mpc-armv7.zip)

**Gen 2** (64-bit): MPC Live III, XL

[![Download KING SP-1200 Sampler 1.0.0 for Gen 2](../assets/download-button.png)](https://github.com/mpcplugins/community-plugins/releases/download/king-sp-1200-sampler-v1.0.0/KING-SP-1200-Sampler-1.0.0-mpc-aarch64.zip)

[![Get updates with MPC Plugins Manager](../assets/updates-button.png)](https://mpcplugins.github.io/p/mpc-plugins-manager/)

**Get updates automatically:** a zip you download by hand never updates itself. Install **[MPC Plugins Manager](https://mpcplugins.github.io/p/mpc-plugins-manager/)** once on your MPC: it shows when a new version of KING SP-1200 Sampler is out and installs it in one tap.

**By hand, step by step:**
1. Click the **DOWNLOAD** button for your MPC above. The zip lands in your **Downloads** folder.
2. Unzip it. On Windows: right-click the file, then **Extract All**. On a Mac: double-click it.
3. Connect your MPC to the computer with its USB cable and switch it to **Computer Mode**, so its **internal drive** shows up on the computer.
4. On the MPC's internal drive, open the folder **VST2 Plugins** (make it if it is not there).
5. Copy the folder **The Disk King - VST - KING SP-1200 Sampler** from the unzipped files into **VST2 Plugins**.
6. On the MPC: **Preferences → Enhancements (Beta)** → turn on **Enable Enhancements** and **External Plugin Support** (needs MPC OS 3.10.1 or later). Restart the MPC.
7. It is an **effect**: put it in an audio track's **Insert Effects** (External Plugins → The Disk King → KING SP-1200 Sampler).

![KING SP-1200](../king-sp-1200/king-sp-1200.png)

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

New to the SP-1200? See the manual links on the [KING SP-1200 page](../king-sp-1200/).

Its own page: Monitor (hear the input through it), Sampler (Idle / Armed / Sampling / Sent to SP), Input meter.

Provided as is, with no warranty. Use at your own risk; The Disk King is not responsible in any way for any loss or damage.
