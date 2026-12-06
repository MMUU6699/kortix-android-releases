# Kortix Android Releases

Direct public signed `arm64-v8a` Release APK downloads for `MMUU6699/CompanyOS` (`dev`).

## Latest — `v1.6.55` (`versionCode 12`)

- **Direct Public Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.55.apk
- **GitHub Release**: https://github.com/MMUU6699/kortix-android-releases/releases/tag/android-v1.6.55
- **Size**: `89,842,186` bytes (`85.68 MiB`)
- **SHA-256**: `7e1fed7ca8dd7efb9cfce023b1c807a4fb7dcf7ea926c6d7008363ce28acce79`
- **Source Commit (`MMUU6699/CompanyOS` `dev`)**: `7bf86149` (`android-v1.6.55`)

### Changes in `v1.6.55`
- Added HUMAIN Voice speaker, Arabic dialect (`ars` Saudi, `apc` Levantine, `arz` Egyptian, `ary` Moroccan), and Nebula delivery emotion (`generation_config.emotion`: `neutral`, `happy`, `sad`, `angry`, `fearful`, `surprised`, `whisper`) selectors in **`LiveVoiceScreen`** + live `config` WebSocket sync in **`useLiveVoiceCall`** and **`voice-ws.ts`**.
- Removed the duplicate top `Auto` pill and bottom-left agent settings button (`mykortix`) in **`LiveVoiceScreen`**, unifying bottom controls into a centered 3-button bar (`Speaker` · `Mic 64pt` · `End Call X`).
- Fixed Android descender clipping (`g` in `English` and other `variant="small"` labels) using `leading-5` in **`LiveVoiceScreen`**.
- Deployed `kortix-api` on Railway (`c9ced7f3`) with `HUMAIN_VOICE_API_KEY` configured and verified `/v1/health`, `/v1/workspaces/.../voice/start`, and `wss://.../v1/voice/ws`.

## Previous Releases
- `v1.6.54` (`versionCode 11`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.54.apk
- `v1.6.53` (`versionCode 10`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.53.apk
- `v1.6.52` (`versionCode 9`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.52.apk
- `v1.6.51` (`versionCode 8`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.51.apk
- `v1.6.50` (`versionCode 7`): https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.50.apk
