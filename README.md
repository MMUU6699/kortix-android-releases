# Kortix Android Releases

Direct public signed `arm64-v8a` Release APK downloads for `MMUU6699/CompanyOS` (`dev`).

## Latest — `v1.6.56` (`versionCode 13`)

- **Direct Public Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.56.apk
- **GitHub Release**: https://github.com/MMUU6699/kortix-android-releases/releases/tag/android-v1.6.56
- **Size**: `89,848,722` bytes (`85.69 MiB`)
- **SHA-256**: `678b4e61747e26b95990fe6fabfe34fbcda38da643c40734dbddd0332824fd92`
- **Source Commit (`MMUU6699/CompanyOS` `dev`)**: `f9f052c2` (`android-v1.6.56`)

### Changes in `v1.6.56`
- **Fixed `missing is_start flag` on Arabic selection (`apps/api`)**: Enforced strict per-UUID `is_start` / `is_final` framing and immediate UUID rotation on language switch or failed stream in `createHumainRealtimeAsrStream` (failed UUIDs are permanently retired and never retried).
- **Fixed stuck `Thinking...` with no audio (`apps/api` + `apps/mobile`)**: Unwrapped v2 SSE `payload` envelopes and parsed v2 `SessionLogMessage` fields (`message_id`, `status: 'complete'`, ISO 8601 `created_at`) in `session-voice-bridge.ts`, added multi-step tool continuation + Postgres journal fallback + explicit 45 s `AGENT_TURN_TIMEOUT`, and synced per-sentence TTS (`audio_sentence_end` / `audio_end` / `playback_done`).
- **Fixed Android voice echo & playback reliability (`apps/mobile`)**: Added mic-to-WS echo gating during `thinking`/`speaking` (+ 350 ms cooldown), FIFO sentence WAV playback queue with duration/error watchdogs, and 15 s connect / 55 s thinking watchdogs in `useLiveVoiceCall.ts`.
- **Upgraded `ParticlesOrb` & Live Voice UX (`apps/mobile` + `packages/ui`)**: Removed the solid background halo disc to match upstream `amunozdev/voiceorbs` (6-tone × 10-alpha luminous particles with additive blending), converted settings into a compact dismissible overlay drawer (backdrop tap + `X`), switched UI to Arabic/RTL automatically when Arabic is selected, fixed Bidi Arabic/English transcript ordering, and placed error banners in a dedicated non-overlapping slot above bottom controls.
- **Deployed `kortix-api` on Railway (`cde2a6e1`, `commit: f9f052c2`)** and verified `/v1/health`, `/v1/workspaces/.../voice/start`, and `wss://.../v1/voice/ws`.

## Previous Releases
- `v1.6.55` (`versionCode 12`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.55.apk
- `v1.6.54` (`versionCode 11`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.54.apk
- `v1.6.53` (`versionCode 10`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.53.apk
- `v1.6.52` (`versionCode 9`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.52.apk
- `v1.6.51` (`versionCode 8`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.51.apk
- `v1.6.50` (`versionCode 7`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.50.apk
