# KINETIC

Palm Voice is a vocal studio for singing, shaping effects with gestures, and building a song one take at a time. It runs in a browser or as a Mac app. You can use its webcam gestures, a regular mouse, or the system pointer from KINETIC Air Mouse.

![Palm Voice playing a demo vocal with the Mouse effects pad](docs/studio.png)

## Quick start

Install Python 3.12 to try the studio locally. For the standalone desktop version, see [Build the Mac app](#build-the-mac-app).

```sh
git clone https://github.com/LeenaMJA/KINETIC.git
cd KINETIC
python3 run.py
```

The launcher opens Palm Voice at [localhost:3000](http://localhost:3000/). Use `python3 run.py --port 3001` if port 3000 is in use. You can also run `python3 server.py` to start the server without opening a browser.

Choose **Play demo** to hear the effects on the included vocal. To sing, put on headphones, switch to **Live**, and choose **Start live**. Allow microphone access and, if you choose **Hands**, camera access. Live media access requires localhost or HTTPS.

## Shape the vocal

| Control | How to use it |
| --- | --- |
| Hands | Open your left thumb and index finger to increase the harmony blend. Pinch your right thumb and index finger to deepen the tremolo. |
| Mouse | Move right on the pad for more harmony and up for more tremolo. The pad holds the last position when the pointer leaves. You can also focus it and use the arrow keys. |
| Sliders | Set harmony blend and tremolo depth directly. Choose a harmony voicing and adjust the tremolo rate in the effects panel. |
| Pitch correction | Use Chromatic to tune toward the nearest semitone, or set the key and major or minor scale. Adjust Strength to hear how much tuning you want. |

To use **KINETIC Air Mouse**, start it separately on your Mac, select **Mouse** in Palm Voice, and move the system pointer over the pad. Palm Voice reads standard pointer events, so the same controls work with a mouse or trackpad. In Live, Mouse mode uses the microphone and releases Palm Voice’s webcam.

## Record and export

1. Start Live and choose **Record layer**. To sing over a backing track, load a local audio file first.
2. Choose **Save layer** when the take is ready. Subsequent takes start alongside your saved layers and backing track from the beginning.
3. Rename the layers and set their levels or mute them. Use **Play layers** to review a take and **Export mix** to download a stereo WAV.

The studio saves processed vocal takes to the current browser profile or desktop app. Save a WAV copy to keep a mix outside the studio.

## Backing tracks

Use **Audio file** for a local track you want to practice with or include in a mix. The studio can play an existing instrumental. To use **Remove vocals**, install FFmpeg, put it on your `PATH`, and install the Python separator dependencies.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-separation.txt
python run.py
```

The first separation downloads and caches a roughly 64 MiB MDX-Net model. To download it ahead of time, run `python server.py --prepare-separator`. Separation runs on the machine hosting Palm Voice. It accepts audio files up to 64 MiB and six minutes and returns a stereo 44.1 kHz instrumental WAV.

**Apple Music** supports separate playback from an Apple Music link. To search the catalog, provide a MusicKit developer token and sign in through Apple. Full playback requires an active subscription and regional availability. The Mac app opens Music directly and hands track links to macOS. Use a local file for vocal separation, synchronized backing, or mix export.

## Project structure

| Files | Role |
| --- | --- |
| `index.html`, `studio.css`, `studio.js`, `visuals.js` | Studio interface, input switching, effect controls, and signal display |
| `tracking.js`, `vendor/` | Webcam landmarks and hand gesture values from MediaPipe |
| `audio.js`, `pitch-worklet.js`, `pitch-correction.js` | Real-time vocal processing, monitoring, and stem capture with Web Audio |
| `layers.js` | IndexedDB storage, synchronized playback, and WAV export |
| `backing.js`, `apple-music.js`, `server.py` | Local backing tracks, Apple Music, and the Python separation service |
| `desktop/` | Electron shell and Mac build scripts |

## Build the Mac app

The app targets macOS 13.4 or later. Use `arm64` for Apple Silicon or `x64` for Intel throughout. Packaging uses Python 3.12, `zip`, `unzip`, `rcodesign`, and the matching Electron 45.6.1 macOS ZIP. Building the FFmpeg helper uses Bash, Zig 0.14.1, GNU Make, and a host C compiler. Keep the original `ffmpeg-8.0.1.tar.xz` next to the unpacked `ffmpeg-8.0.1` directory so the backend build can verify and include the source archive. [Electron 45.6.1](https://github.com/electron/electron/releases/tag/v45.6.1) · [FFmpeg releases](https://ffmpeg.org/releases/)

```sh
bash desktop/build-macos-ffmpeg.sh arm64 /path/to/ffmpeg-8.0.1 build/ffmpeg-arm64

python3 desktop/prepare-macos-backend.py \
  --arch arm64 --output build/backend-arm64 --cache build/cache \
  --ffmpeg build/ffmpeg-arm64/ffmpeg --ffmpeg-source /path/to/ffmpeg-8.0.1

python3 desktop/build_macos.py \
  --arch arm64 --electron-zip /path/to/electron-v45.6.1-darwin-arm64.zip \
  --backend build/backend-arm64 --output build/Palm-Voice-Mac-arm64.zip \
  --signer rcodesign
```

Open the resulting ZIP and launch **Palm Voice.app**. The build script applies an ad hoc signature. If macOS asks you to approve the app, follow the per-app instructions in Privacy & Security. For desktop development with Electron already on your `PATH`, run `electron desktop`. [Apple’s launch instructions](https://support.apple.com/en-us/102445)

Browser checks exercised demo playback, pointer and keyboard controls, live recording with simulated media, and WAV export. Native macOS launch and Apple Music account playback still need verification on their respective platforms.

## Credits

- The demo vocal is a solo arpeggio from VocalSet, used under CC BY 4.0. [Recording credit and edits](media/README.md)
- Hand tracking uses MediaPipe Tasks Vision and the Hand Landmarker model. [Upstream files and license](vendor/README.md)
- Vocal removal uses the UVR MDX-Net Inst HQ 3 model. [Model release](https://github.com/TRvlvr/model_repo/releases/tag/all_public_uvr_models)
