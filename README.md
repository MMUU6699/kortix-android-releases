# Kortix Android Releases

Direct public signed `arm64-v8a` Release APK downloads for `MMUU6699/CompanyOS` (`dev`).

## Latest — `v1.6.54` (`versionCode 11`)

- **Direct Public Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.54.apk
- **GitHub Release**: https://github.com/MMUU6699/kortix-android-releases/releases/tag/android-v1.6.54
- **Size**: `89,834,182` bytes (`85.67 MiB`)
- **SHA-256**: `006a01c389c554d2e728b7ab917bd190d765081cf78a7335e76d925c0db43eff`
- **Source Commit (`MMUU6699/CompanyOS` `dev`)**: `39c1749c` (`android-v1.6.54`)

### Changes in `v1.6.54`
- Wired the primary **Live Voice Waveform button** and project-level full-screen **`LiveVoiceScreen`** across **`ProjectHome`** (app launch / New Session screen), **`SessionConnecting`**, and **`SessionPage`**.
- Fixed **`ProjectHome`** (`HomeComposer`) draft clearing on accepted send (clears displayed text, paste tiles, persisted store, and Android IME buffer once; retains draft on pre-acceptance failure).
- Fixed **`ParticlesOrb`** Skia paints to use unambiguous 6-digit hex + `setAlphaf` and luminous Kortix purple/blue/white `THEME` tones matching `voiceorbs.vercel.app/orbs/particles-orb`.
- Aligned **`LiveVoiceScreen`** bottom calm controls with centered 64pt Mic Mute/Interrupt button above the Agent pill · Speaker toggle · End Call X bar, with localized Arabic/English error feedback (`404`, `503`, `402`, `429`, mic permission).
- Routed mobile voice start/end calls through `@kortix/sdk`'s `authenticatedRequest` (zero SDK-boundary violations).

## Previous Releases
- `v1.6.53` (`versionCode 10`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.53.apk
- `v1.6.52` (`versionCode 9`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.52.apk
- `v1.6.51` (`versionCode 8`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.51.apk
- `v1.6.50` (`versionCode 7`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.50.apk
