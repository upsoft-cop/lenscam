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
3. Double-click `LensCam.exe` and follow the text in its window. In your video-call app, choose the camera **OBS Virtual Camera**.

## The LensCam window

- The preview shows what the webcam sends. Untick **Preview** to save CPU.
- Lens buttons (**A**, **.4×**, **1×**, **2.5×**…) switch the phone's lens. **All lenses…** lists every camera the phone has.
- Drag the **Zoom** slider, or scroll the mouse wheel over the preview, to zoom.
- With several phones connected, pick one in the **Phone** box at the top right.
- Rotate and flip are set on the phone.
- The window follows the Windows language (English or Vietnamese); `LensCam.exe --lang en|vi` picks one.
- Log file: `%LOCALAPPDATA%\LensCam\lenscam.log`.

## Privacy

Video goes only through the USB cable to your own computer. Nothing is uploaded to the internet. See the [privacy policy](https://sites.google.com/view/lenscam-privacy).

## Notes

- Windows may show a SmartScreen warning because the program is not code-signed yet: click **More info → Run anyway**.
- The `adb` folder contains Android Debug Bridge from the Android SDK platform-tools (see `adb/NOTICE.txt`).

Contact: info.upsoftware@gmail.com
