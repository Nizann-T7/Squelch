<p align="center"><img src="images/banner.png" alt="Squelch" width="720"></p>

<p align="center"><b>Real airliner radio sound for vPilot</b><br><a href="README.fr.md">Français</a> · <a href="../../releases/latest">Download</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="../../issues/new/choose">Report a problem</a></p>

<p align="center"><img src="https://img.shields.io/github/v/release/Nizann-T7/Squelch?label=version&color=2e7d5a" alt="Latest version"> <img src="https://img.shields.io/github/downloads/Nizann-T7/Squelch/total?label=downloads&color=2e7d5a" alt="Downloads"> <img src="https://img.shields.io/badge/MSFS-2020%20%7C%202024-262b34" alt="MSFS 2020 and 2024"> <img src="https://img.shields.io/badge/price-free-262b34" alt="Free"></p>

Squelch makes VATSIM voices sound like a real cockpit radio: the tone of a pilot's headset or of the cockpit speaker, static, clicks, and the squeal when two people talk at once. It was tuned by ear and by measurement against real recordings.

**[Features](#what-it-does)** · **[Install](#install)** · **[Aircraft](#what-you-need)** · **[GSX](#ground-crew-with-gsx)** · **[Help](#something-is-wrong)** · **[Privacy](#privacy)**

## What it does

- **Headset or cockpit speaker**, switched automatically: speaker at the gate and in cruise, headset the rest of the time. A joystick button can do it too. On the speaker, the voice blends into the cockpit noise, as in real life.
- **Follows your radio panel**: turn VHF 1 or VHF 2 in the cockpit and the volume follows. A radio you turn off goes silent.
- **Even voices**: a pilot with a quiet microphone is as easy to hear as the controller.
- **Distance**: more static when the controller is far away, and broken words at the edge of range if you want.
- **3D cockpit speaker** (optional): the speaker stays in its place when you turn your head, and sounds farther away when you move back. Needs MSFS 2024.
- **HF sound** on the Shanwick, Gander and New York oceanic frequencies: the static keeps going for as long as you are on the frequency.
- **SELCAL**: the real tones of your code on an oceanic frequency, then an Airbus buzzer when you fly an Airbus. The code comes from vPilot by itself.
- **GSX**: the ground crew talks to you on the interphone. Announcements and passengers keep their normal sound.
- **On the MSFS 2024 tablet**: every setting is in the cockpit. Nothing to switch to on the desktop.

<p align="center"><img src="images/tablet-radio-en.png" alt="Squelch on the MSFS 2024 tablet, Radio page" width="49%"> <img src="images/tablet-effects-en.png" alt="Squelch on the MSFS 2024 tablet, Effects page" width="49%"></p>

## Install

1. Close vPilot, then download and run **[Squelch-Setup.exe](../../releases/latest)**.
2. In vPilot, open **Settings > Audio**:
   - **Output Device**: choose an output you don't listen to (a monitor's HDMI, a digital output...). Otherwise you hear every voice twice.
   - Tick **Disable realistic ATC audio effects**.
3. In MSFS 2024, open the tablet in the cockpit, then the **Squelch** app. Choose your headset and press **Start**.

Squelch then opens and closes by itself with vPilot. Do not minimize vPilot to the taskbar; it can stay hidden behind MSFS.

**Windows may show "Windows protected your PC"** because the installer is not signed (a certificate costs money every year). Click *More info*, then *Run anyway*. Only download Squelch from this page.

## What you need

- Windows 10 (version 2004) or Windows 11, 64-bit
- vPilot
- MSFS 2024 for the tablet app. With MSFS 2020, Squelch uses its own window.

| Aircraft | Turn a radio on or off | Volume knobs |
|---|---|---|
| Fenix A320 family | Yes | Yes |
| iniBuilds Airbus | Yes | Yes |
| Synaptic A220 | Yes | VHF 1 and 2 (speaker: see PS) |
| PMDG 777 | Yes | With a small add-on (see PS) |
| PMDG 737 | Still being tested | Still being tested |
| Any other aircraft | Not yet | Not yet |

The radio sound works in every aircraft, even when its buttons are not followed.

**PS: two small add-ons**, with permission from PMDG and Synaptic. Unzip the file, copy the folder into your Community folder, then restart MSFS.

- **[PMDG 777](../../releases/tag/v0.2)** (`Squelch-ACP-PMDG-777.zip`): the volume knobs on the audio panels turn, and Squelch follows them. For 777 version **2.4.147**.
- **[Synaptic A220](../../releases/tag/v0.2)** (`Squelch-ACP-A220.zip`): a left click pulls or pushes the knobs, and the speaker knob sets the volume. For A220 version **1.0.14**.

Before every update of the aircraft, delete the add-on's folder: it is made for one exact version.

## Ground crew with GSX

To hear the ground crew on the interphone:

1. In the GSX audio settings, set **Communications Audio Device** to an output you don't listen to. It can be the same one as vPilot's.
2. In Squelch, open **Options** and choose the same output under **Ground mechanic's voice (GSX)**.

Trucks and baggage keep their normal sound.

## Something is wrong?

Press **All good?** in Squelch first: it checks your setup and tells you what to change. **Test the sound** plays a voice without being connected.

| What happens | What to do |
|---|---|
| You hear every voice twice | In vPilot, set **Output Device** to an output you don't listen to. |
| You don't hear ATC | Check that Squelch is started, and that your VHF is not at zero in the cockpit. |
| There is static all the time, or the sound is muddy | In vPilot, tick **Disable realistic ATC audio effects**. |
| The knobs do nothing | Turn VHF 1, then VHF 2 once. Check that your aircraft is in the table above. |
| The wrong radio goes silent | Do not minimize vPilot to the taskbar. |
| You don't hear the SELCAL tones | Type your code in vPilot's connection window, and restart vPilot once after an update. |
| The app is not on the tablet | Restart MSFS 2024 after installing. |
| The ground crew is silent | Choose the same output in GSX and in Squelch (see above). |
| ATC is gone after uninstalling | In vPilot, choose your headset again as **Output Device**. |

Still stuck? In Squelch, **Options > Report a problem** puts a file on your desktop. [Open a report](../../issues/new/choose) and attach it. It does not contain your VATSIM login, your Windows name or any recording.

## Updates

Squelch takes care of it: a new version installs by itself just before Squelch opens, never while it is running. vPilot can stay open. A **What's new** page then tells you what changed. Every version is in the [changelog](CHANGELOG.md). From 0.1, click the blue button once. The two add-ons are updated by hand.

## Privacy

- Squelch processes vPilot's sound and, if you choose it, the GSX ground crew's. It also measures how loud your PC is, to adjust the volume. It never opens your microphone, and nothing changes in what others hear from you.
- No sound is recorded or sent.
- It never reads your vPilot settings or your VATSIM login. vPilot only gives it your SELCAL code.
- It downloads the public VATSIM lists (stations and flights) and looks for updates on this page. You can turn both off.

## Uninstall

Windows Settings > Apps > Squelch. Everything is removed: the program, your settings, the tablet app, the vPilot plugin and both add-ons. vPilot's own SELCAL sound is restored. Then choose your headset again in vPilot.

---

Squelch is an independent project, not affiliated with VATSIM, vPilot, Microsoft or any aircraft developer.
