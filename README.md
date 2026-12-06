# Kortix Android Releases

Public Android release APK distribution for Kortix Mobile (`com.kortix.application`, `arm64-v8a`).

## Latest Release: v1.6.53 (versionCode 10)

- **Direct Public APK Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.53.apk
- **Source Commit**: `MMUU6699/CompanyOS@f25880a8` (tag `android-v1.6.53`)
- **Size**: `89,823,286` bytes (`85.66 MiB`)
- **ABI**: `arm64-v8a`
- **SHA-256**: `7cc672b366520cf94453a76b4eac8f4453e18f88d10b550cef60a5660256ea22`

### Highlights

- **Stuck Sent-Text Root Fix (`ComputerDockShell` + `SessionChatInput` + `useComposerDraft`)**: Eliminates React unmount/remount of `SessionChatInput` across idle/busy transitions, synchronously clears persisted drafts and Android Fabric IME composing text on send, restores unsent drafts cleanly on pre-acceptance failure, and isolates drafts per `sessionId`.
- **Unified Single Primary Action Button (Mobile + Web)**: One circular button in the trailing slot swaps cleanly between **Start Live Voice Call** (idle + empty, distinct from Dictation mic), **Send (`↑`)** (idle + content), and **Stop (`■`)** (busy, even when typing a new draft — Stop preserves the draft without sending).
- **Server-Backed HUMAIN Live Voice + MIT `ParticlesOrb` (Mobile + Web)**: Full-screen calm Live Voice UI with the MIT 720-particle 3D Fibonacci `ParticlesOrb` rendered natively via `@shopify/react-native-skia`, wired to Kortix `/v1/voice/ws` (one-time opaque ticket auth, real Kortix session agent & permissions, HUMAIN Realtime ASR `codeswitch` Arabic/English + Nebula TTS 24 kHz playback, speaker/earpiece routing via `MODIFY_AUDIO_SETTINGS`, mic permission gate, mute, barge-in, and full teardown on close).
- **`ComputerSheet` Stability**: 300 ms trailing busy debounce + running-step coherence eliminates `Finished`/`Live` flicker on terminal steps, and completed Browser steps without screenshots expand structured command/page details cleanly instead of leaving an empty void.
