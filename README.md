# YTMS Music Test

A tiny probe to find out whether a homebrew app can use the PS5's **system music service**
(the one that gives Spotify background playback and the control-center music card) on firmware 5.00+.

It is **not** a music player. It registers as a music app, loads a test page, and shows on screen
what the system allows. Nothing is installed permanently; delete it when you're done.

## You need
- A jailbroken PS5 on **firmware 5.00 or newer** (the mechanism does not exist before 5.00).
- Any ELF loader / homebrew loader that mounts an app folder (e.g. ShadowMountPlus).
- Internet on the console (the test page is loaded from the web).

## Try it
1. Copy the `YTMT00000` folder to where your loader reads apps (e.g. `/data/homebrew/`).
2. Open **YTMS Music Test** from the Home screen.
3. On the page, press **1** and **2**: do you hear a tone?
4. Press the **PS button**, open a **game**, and check:
   - does the tone keep playing in the background?
   - does a **music card** appear in the control center, with working play / pause / next?
5. Take a photo of the **Log** box and of the control center, and send it back.

## What the result means
- If the app doesn't appear or won't open → the loader can't launch a "music-core" app this way.
- If it opens but "System music API" says *not present* → this firmware doesn't expose it to us.
- If the tone plays and survives backgrounding with a working control-center card → it works, and
  YTMS can get native background playback.
