# Clip Studio

Clip Studio turns your full-session Valorant recordings (from OBS, Streamlabs
and the like) into captioned highlight clips.

- **Clip Capture** scans a recording for kills, multi-kills, rounds, yelling and
  laughter, lets you pick and trim the moments, and exports each one with its
  audio tracks kept separate.
- **Clip Studio Editor** captions each speaker on their own lane, adds overlays,
  and exports finished clips or a compilation.

Windows 10 or 11, 64-bit. An NVIDIA graphics card makes captioning much faster
but isn't required.

## Install

1. Open the [latest release](../../releases/latest) and download
   **`Clip Studio Setup x.y.z.exe`** (about 80 MB).
2. Run it. Windows may show **"Windows protected your PC"** because the
   installer isn't signed: click **More info → Run anyway**.
3. It installs for your Windows account only (no admin prompt) and opens
   Clip Capture.
4. The first-run setup walks you through the rest. The caption engine is a
   separate download of about 4 GB (it unpacks to about 9 GB), so allow some
   time on that step.

To update, download the newer installer and run it over the old one. Your
settings, styles and engine are kept.

## Uninstall

Settings › Apps › Installed apps › **Clip Studio** › Uninstall. Tick
**"Also delete the engine…"** to free about 9 GB as well. Your clips and
edited videos are never deleted.

## Recording tips

Clip Capture works best with recordings that keep each audio source on its own
track (for example OBS or Streamlabs with separate tracks for your mic,
Discord, the game and Valorant voice chat). The setup's Audio step figures out
which track is which.

## Licences

Clip Studio includes FFmpeg (GPL), uv (MIT), and the Montserrat and Bebas Neue
fonts (SIL Open Font License). Their licence texts are installed alongside the
apps.
