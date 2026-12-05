# Voice Samples recorder

Records voice samples for AI training and saves them on your phone as numbered WAV files:

    Music/VoiceSamples/1.wav
    Music/VoiceSamples/2.wav
    Music/VoiceSamples/3.wav ...

- Format: WAV, 16 kHz, mono, 16-bit (standard for speech/AI training)
- Numbering continues from the highest number already in the folder
- Requires Android 10 or newer; no storage permission needed, only the microphone

## Get the APK (no Android Studio needed)

1. Create a free account at github.com and make a new empty repository.
2. Upload everything in this folder to it (keep the `.github` folder).
3. Open the repository's **Actions** tab, wait for "Build APK" to finish (about 3-5 minutes).
4. Open the finished run, download the **VoiceSamples-APK** artifact, unzip it, and copy `app-debug.apk` to your phone.
5. Tap the file on your phone and allow "Install unknown apps" when asked.

## Or build it in Android Studio

Open this folder in Android Studio, then Build > Build APK(s). The file ends up in `app/build/outputs/apk/debug/`.
