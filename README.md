# Toot Studio

An Android app that composes music from farts (and any other noise you feed it).

- Record sounds with the phone's mic, or pick audio files.
- Each sound is trimmed, its pitch is detected, and it is given a job: kick, snare, hat, bass, chords or melody.
- Choose a style (Pop, Hip-hop, Techno, Disco, Blues, Reggae, Waltz, Polka, Lullaby, Metal), key, scale/mood,
  tempo, length, melody busyness, silliness and swing, then compose. Every song has a number so it can be recreated.
- Tap the arrangement grid to add or remove notes and drum hits.
- Export a WAV to Music/Toot Studio and share it.
- Sounds and settings are saved on the phone.

## Install
Open **Releases** on this repository from your phone, download `TootStudio.apk`, and install it.
Every push to `main` builds a new APK automatically (GitHub Actions).

## Code
- `app/src/main/assets/index.html`: the whole composer (Web Audio API).
- `app/src/main/java/.../MainActivity.java`: the Android shell (mic permission, file picker, saving and sharing).

`app/toot.keystore` signs the APK so that updates install over the previous version. It is a hobby-app key; use your own for anything published to a store.
Fonts: Rubik and Inter are downloaded from github.com/google/fonts during the build (SIL Open Font License).
