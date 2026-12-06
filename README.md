# Kortix Android Releases

Public Android release APK distribution for Kortix Mobile (`com.kortix.application`, `arm64-v8a`).

## Latest Release: v1.6.51 (versionCode 8)

- **Direct Public APK Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.51.apk
- **Source Commit**: `MMUU6699/CompanyOS@0b876064` (tag `android-v1.6.51`)
- **Size**: `89,765,018` bytes (`85.6 MiB`)
- **ABI**: `arm64-v8a`
- **SHA-256**: `47546eb6b38465ec60cd69b06c2aa1d55fd837a1dc187e43c08dde08073d1004`

### Highlights

- Official MIT-licensed `live-status-loading.json` from `Simpleyyt/ai-manus` played at `speed=2` via `lottie-react-native` (`ManusLiveStatusOrb`) strictly during active `Working`, with static states for `Ready`, `Waiting`, `Waking`, `Stopped`/`Offline`, and `Error`.
- Manus-inspired 3-plane floating miniature computer card (`64×44dp`, `+8dp` protrusion, soft elevation) above the `46dp` recessed status tray, supporting live validated screenshots, miniature terminal/file/browser/MCP previews, and honest inactive/ready monitor placeholder.
- Real session phase binding (`pendingQuestions`/`pendingPermissions` -> `Waiting`, latest turn `error` -> `Error`) and behavior-based tool classification excluding delegation (`agent`, `agent_spawn`, `task`, `session_spawn`) while preserving `agent-browser`, `kortix_connectors`, `kortix_apps`, `kortix_artifacts`, and `kortix_drives`.
- Untouched `SessionChatInput` / `Composer` and preserved `ComputerSheet` `Live view` & `Take control`.
