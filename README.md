# Kortix Android Releases

Direct public signed `arm64-v8a` Release APK downloads for `MMUU6699/CompanyOS` (`dev`).

## Latest — `v1.6.57` (`versionCode 14`)

- **Direct Public Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.57.apk
- **GitHub Release**: https://github.com/MMUU6699/kortix-android-releases/releases/tag/android-v1.6.57
- **Size**: `89,856,062` bytes (`85.69 MiB`)
- **SHA-256**: `dd045b5bd8df6ca3383f16ec81d1cbe5b680b7699c4508a02f5f95619ca8131b`
- **Source Commit (`MMUU6699/CompanyOS` `dev`)**: `2576d78f` (`android-v1.6.57`)

### Changes in `v1.6.57`
- **Fixed App Deployment TLS, Background classification, and non-Git persistence (`4f505237`, `apps/api` + `packages/shared` + `packages/ui` + `apps/web`)**:
  - Replaced broken wildcard `*.apps.up.railway.app` URLs on single-host shared PaaS with valid HTTPS path-mounted URLs (`https://<api-host>/apps/<routeKey>/`), isolated per-App cookies (`kortix_app_access_<routeKey>`, `Path=/apps/<routeKey>`), and HTML `<base href="/apps/<routeKey>/">` rewriting.
  - Added durable Postgres persistence for App settings (`display`, `access`, `env`, `uses`) in non-Git workspaces without breaking `kortix.yaml` commit sync in Git-connected workspaces.
  - Auto-listed deployed static sites with `index.html` unless explicitly set to `display.listed: false`, and clarified Workspace Git settings for non-Git workspaces.
- **Cut Live Voice TTS Latency & Synced Speaking State (`0860d4f7`, `2576d78f`, `apps/api` + `packages/ui` + `apps/mobile`)**:
  - Added early clause/word chunking (`FIRST_CHUNK_MIN_WORDS`, `FIRST_CHUNK_MIN_CHARS`) and `audio_segment_start` markers in `session-voice-bridge.ts` and `voice-ws.ts`, cutting simulated Mobile audio-behind-text latency from `2,929 ms` → `509 ms` (-82.6%) on medium Arabic replies and `2,530 ms` → `399 ms` (-84.2%) on English replies.
  - Stopped premature `state: 'speaking'` before the first PCM byte; `Speaking` now activates strictly when audible playback begins (`0 ms` false-speaking silence).
  - Implemented progressive double-buffered WAV playback with 4 ms edge fades and generation-guarded barge-in cancellation on Android (`useLiveVoiceCall.ts`), plus spoken vs queued caption highlighting without delaying text display.
- **Fixed `ParticlesOrb` Disappearing During Web Search / Web Tools (`0860d4f7`, `2576d78f`, `apps/mobile` + `packages/ui`)**:
  - Kept Skia `<Canvas>` (`ParticlesOrb.tsx`) and Web `<canvas>` (`particles-orb.tsx`) permanently mounted across `connecting`, `listening`, `thinking`, `tool_state` (`web_search`, `web_fetch`, etc.), `speaking`, `permission_required`, and `error` transitions with zero remounts.
  - Added localized tool-working status labels (`يبحث على الويب…`, `يتصفح الويب…`) and explicit recovery from `permission_required` / tool errors so calls never stick in `Thinking`.
- **Deployed `kortix-api` on Railway (`01685394-f424-4009-b65e-c167960a43e9`, `commit: 2576d78f`)** and verified `/v1/health`, strict HTTPS App TLS + cookie exchange + reload, non-Git `PATCH display`, and `/v1/voice/ws`.

## Previous Releases
- `v1.6.56` (`versionCode 13`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.56.apk
- `v1.6.55` (`versionCode 12`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.55.apk
- `v1.6.54` (`versionCode 11`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.54.apk
- `v1.6.53` (`versionCode 10`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.53.apk
- `v1.6.52` (`versionCode 9`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.52.apk
- `v1.6.51` (`versionCode 8`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.51.apk
- `v1.6.50` (`versionCode 7`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.50.apk
