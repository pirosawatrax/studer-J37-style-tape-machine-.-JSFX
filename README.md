J37 Tape Machine (JSFX) - README
================================

== Overview
A JSFX effect for REAPER inspired by the Studer J37 tape machine.
It is unofficial, not affiliated with Studer, and not an exact model of the hardware.

Signal flow:
Input -> record amp -> record EQ -> tape saturation -> head bump -> gap loss
-> wow/flutter -> degradations (noise, crosstalk, print-through, dropout, hiss)
-> repro EQ -> playback amp -> output

== Installation
Copy J37_Tape_Machine.jsfx into REAPER's Effects folder.
  Linux  : ~/.config/REAPER/Effects/
  Windows: %APPDATA%\REAPER\Effects\
  macOS  : ~/Library/Application Support/REAPER/Effects/
Search for "J37 Tape Machine" in the FX browser (press F5 to rescan if needed).

== Quick start
1. Choose the 0 VU reference (default -18 dBFS).
2. Set VU Meter Source to Input and use Input (dB) to sit around 0 VU.
3. For more tape saturation, raise Input and lower Output by the same amount.
4. Use 2x while mixing, or 1x when you need less latency while recording.

== Pages
== PAGE == [Global]           Chooses which sliders are shown: Global / Pre 1 / Pre 2 /
                             Tape 1 / Tape 2 / Amp / Show All. Input and Output stay visible.
                             It does not change the sound (REAPER 6.30 or later).

== Global
Values in [ ] are defaults.
Tape Speed [15 IPS]          Affects EQ, high end, head bump and speed variation.
Tape Formula [811]           888/811/815. Changes headroom, hysteresis and hiss level.
EQ Standard [CCIR]           Record/repro EQ: CCIR (15ips=35us, 7.5ips=70us), NAB (50us+3180us), Off.
Input (dB) [0]               Input gain.
Output (dB) [0]              Output gain.
0 VU = (dBFS peak) [-18]     Sine peak level that reads 0 VU. Sets how hard each stage is driven.
VU Meter Source [Output]     Input / Tape (just before tape) / Output.
Noise (Master) [On]          Turns hiss and hum on/off (does not affect Asperity).
Oversampling [2x]            1x / 2x / 4x. Higher means less aliasing and more CPU.

== Pre: input transformer / record amp
Section [On]                 Enables this section.
Trans Drive [0.5]            Transformer saturation amount.
Trans Low Fc (Hz) [100]      Low-band detector frequency; bass level below it adds drive.
Trans Attack (ms) [20]       Detector attack time.
Trans Release (ms) [200]     Detector release time.
Trans Low Sensitivity [0.5]  How much bass level increases the drive.
Cathode Shelf Fc (Hz) [120]  Low shelf frequency.
Cathode Shelf Gain (dB) [0]  Low shelf amount; negative values cut bass (0 = no effect).
Trans Resonance (kHz) [22]   Transformer high resonance frequency.
Cathode Bypass Ck (uF) [50]  Cathode bypass capacitor; smaller = less bass (0 = no capacitor: lower level, less distortion).
Cathode Rk (Ohm) [680]       Cathode resistor; sets the bass corner together with Ck.
Cathode Sensitivity [2.0]    Cathode feedback strength.
Asymmetry [0.2]              Positive/negative asymmetry; adds even harmonics.
Tube Drive [2.0]             Tube saturation amount (small-signal level is unchanged).
Tube Bias [0.2]              Operating point; changes the character of distortion.
Choke Res Fc (kHz) [16]      Choke resonance frequency.
Choke Res Q [0.8]            Choke resonance sharpness.
Choke Res Gain (dB) [2.5]    Choke resonance boost.
Plate LPF (kHz) [32]         Upper bandwidth limit.
Output Sat Drive 1 [1.0]     Output stage saturation, first step.
Output Sat Drive 2 [3.0]     Output stage saturation, second step.
Output Sat Threshold [0.55]  Level where saturation starts.
Amp Hiss [0.5]               Amplifier hiss level.
Hiss Drive Link [0.3]        Slightly raises hiss (up to +50%); does not follow the actual drive.
Hum [0.5]                    Mains hum level.
Hum Drive Link [0.1]         Slightly raises hum (up to +20%); does not follow the actual drive.
Hum Frequency [50 Hz]        50 or 60 Hz.

== Tape
Section [On]                 Enables the tape section, including record/repro EQ.
Bias [1.0]                   0=Under, 1=Nominal, 2=Over. In this plugin, raising it saturates
                             slightly more, and above 1 it also loses highs (unlike real tape).
Record Drive [1.0]           Tape saturation depth (level stays about the same).
Thickness [0.5]              Thicker tape loses a little more high end.
Saturation [1.0]             Strength of the magnetization curve.
Hysteresis Width [0.2]       Width of the hysteresis (dependence on past input).
Coercivity [0.5]             Strength of the hysteresis effect.
Head Bump [0.5]              Low boost: 40/100 Hz at 15ips, 20/50 Hz at 7.5ips.
Wow/Flutter Depth [0.3]      At 1.0 about +/-0.25% at 15ips, 1.5x that at 7.5ips
                             (random variation can push it slightly higher).
Wow Rate (Hz) [3.5]          Wow speed. Drift runs at 0.317x, flutter at 2.618x.
Flutter Mix [0.3]            Amount of the faster flutter component.
Scrape Flutter [0=off]       Fine jitter from tape friction (up to +/-5us).
Gap Loss [Off]               Head gap high-frequency loss (15ips=18kHz, 7.5ips=12kHz).
Asperity [0=off]             Grainy noise that follows the signal level.
Crosstalk [0=off]            L/R leakage (0.02 is about -34 dB).
Print-through [0=off]        Level of pre- and post-echo (0.1 = -20 dB).
Print-through Time (ms) [120] Echo spacing.
Dropout [0=off]              Maximum depth of brief level dips (about 1 per second, 1-11 ms).
Hiss [0.2]                   Tape hiss level.
Hiss Brightness [0.5]        0 = dark, 1 = white.

== Amp: playback amp
Section [On]                 Enables this section.
Output Drive [0.5]           Push-pull stage saturation.
Feedback [0.3]               Higher raises the level where distortion starts (simplified feedback).
Transformer Color [0.2]      Low cut (up to 20 Hz) and a boost near 18 kHz (up to +2 dB).

== VU meters
Needle meters for L/R. The lamp lights when the output reaches -0.1 dBFS.

== Latency
Reported to the DAW automatically.
  Oversampling 2x/4x : 96 samples
  Tape section on    : about 5 ms
  Print-through on   : plus the print-through time

== Notes
- Do not stack it with the separate J37 plugins, or the processing is doubled.
- 4x is CPU heavy, and sounds slightly darker than 2x.
- The internal rate is capped at 384 kHz (at 192 kHz, 4x runs as 2x).
- Tested with ysfx (a JSFX-compatible engine). Not tested in REAPER itself, including the VU display.
