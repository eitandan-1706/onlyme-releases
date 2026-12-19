# OnlyMe – test builds (Windows)

OnlyMe is a voice-locked virtual microphone: only your voice reaches the app that listens
(AI assistants, dictation, calls). Modes: Only Me, Free, Mute. Everything runs on your computer; no network access.

**v2: no launcher scripts (v1's `.bat` files were flagged by Defender as `Trojan:Script/Ulthar.A!ml`, a machine-learning guess).** Early test build, not code-signed. Windows may show "unknown publisher" – More info, then Run anyway.

## Download
**[OnlyMe-windows-v2.zip](https://github.com/eitandan-1706/onlyme-releases/raw/main/OnlyMe-windows-v2.zip)** (31 MB)

SHA-256 of the zip: `5350422ec8ffa4d9d3e96f6720151717bbc0cc8cf35ced95219f770bb046ef75`
(PowerShell: `Get-FileHash OnlyMe-windows-v2.zip`)

## Install and test
1. Install the free VB-Cable virtual audio cable from https://vb-audio.com/Cable/ (run its setup as Administrator, then restart Windows).
2. Unzip, e.g. to `C:\OnlyMe`.
3. Double-click `onlyme.exe` and choose **1** (Calibrate): you read 12 sentences aloud, then a second person reads 12 (about 5 minutes).
4. Double-click `onlyme.exe` again and choose **2** (Run). Keep the window open. Type `1` + Enter = Only Me, `2` = Free, `3` = Mute.
5. In the app that should hear you, choose **CABLE Output (VB-Audio Virtual Cable)** as the microphone.
6. Test: you speak in Only Me mode and it passes; the other person speaks and it stays silent.

Please report: words cut off at the start of your sentences, other voices that leak through, delay,
and any error text. The file `data\calibration.json` helps tune the thresholds.
