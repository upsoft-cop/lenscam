# LensCam for PC

LensCam turns your Android phone into a USB webcam for Windows. Pick the exact lens on your phone (ultra-wide, main or telephoto) and use it in Zoom, Google Meet, Microsoft Teams, OBS and other apps.

This repository hosts the Windows receiver. The phone app is on Google Play: **LensCam: USB Webcam for PC**.

## Download

Get `LensCam-PC-win64-<version>.zip` from [Releases](../../releases/latest), unzip it anywhere and run `LensCam.exe`.

## One-time setup

1. Install [OBS Studio](https://obsproject.com). Open it once, click **Start Virtual Camera**, then **Stop Virtual Camera**, and close OBS. LensCam uses this virtual camera driver.
2. On the phone, turn on **Developer options** and **USB debugging**.
3. Install LensCam from Google Play.

## Every time

1. Connect the phone with a USB cable and tap **Allow** on the USB debugging prompt.
2. Open LensCam on the phone and tap the round button.
3. Double-click `LensCam.exe`. In your video-call app, choose the camera **OBS Virtual Camera**.

## Commands

Type in the LensCam window, then press Enter:

| Command | Action |
|---|---|
| `ls` | list lenses |
| `l <n>` | switch to lens number n |
| `la` | list all cameras |
| `z <x>` | zoom, e.g. `z 2.5` |

Options: `--rotate 90`, `--mirror`, `--serial <id>` (when several phones are connected), `--help`.

## Privacy

Video goes only through the USB cable to your own computer. Nothing is uploaded to the internet. See the [privacy policy](https://sites.google.com/view/lenscam-privacy).

## Notes

- Windows may show a SmartScreen warning because the program is not code-signed yet: click **More info → Run anyway**.
- The `adb` folder contains Android Debug Bridge from the Android SDK platform-tools (see `adb/NOTICE.txt`).

Contact: info.upsoftware@gmail.com
