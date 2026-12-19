# OnlyMe – test builds (Windows)

OnlyMe is a voice-locked virtual microphone: only your voice reaches the app that listens
(AI assistants, dictation, calls). Modes: Only Me, Free, Mute. Everything runs on your computer; no network access.

**Early test build, not code-signed.** Windows may show "unknown publisher" – More info, then Run anyway.

## Download
**[OnlyMe-windows.zip](https://github.com/eitandan-1706/onlyme-releases/raw/main/OnlyMe-windows.zip)** (31 MB)

SHA-256 of the zip: `35113410c1d288d40a717cd8e4e2697b689802af87f0045f61ad5de80f46c37d`
(PowerShell: `Get-FileHash OnlyMe-windows.zip`)

## Install and test
1. Install the free VB-Cable virtual audio cable from https://vb-audio.com/Cable/ (run its setup as Administrator, then restart Windows).
2. Unzip, e.g. to `C:\OnlyMe`.
3. Double-click `1-calibrate.bat`: you read 12 sentences aloud, then a second person reads 12 (about 5 minutes).
4. Double-click `2-run.bat` and keep the window open. Type `1` + Enter = Only Me, `2` = Free, `3` = Mute.
5. In the app that should hear you, choose **CABLE Output (VB-Audio Virtual Cable)** as the microphone.
6. Test: you speak in Only Me mode and it passes; the other person speaks and it stays silent.

Please report: words cut off at the start of your sentences, other voices that leak through, delay,
and any error text. The file `data\calibration.json` helps tune the thresholds.
