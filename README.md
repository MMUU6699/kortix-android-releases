# Kortix Android Releases

Public Android release APK distribution for Kortix Mobile (`com.kortix.application`, `arm64-v8a`).

## Latest Release: v1.6.52 (versionCode 9)

- **Direct Public APK Download**: https://raw.githubusercontent.com/MMUU6699/kortix-android-releases/main/kortix-v1.6.52.apk
- **Source Commit**: `MMUU6699/CompanyOS@4227d234` (tag `android-v1.6.52`)
- **Size**: `89,775,098` bytes (`85.62 MiB`)
- **ABI**: `arm64-v8a`
- **SHA-256**: `60bcedc129b43771a07286b221ea12dc58cf4f7192ebffed98bbea112fbc82ae`

### Highlights

- **Active-Only ComputerDock Lifecycle**: Appears strictly while the agent is actively executing in the current session, and automatically disappears (removing tray, border, shadow, card, thumbnail, and 54dp slot together) when finished, stopped, cancelled, errored, offline, or waiting for user input/permission — never leaving `"Ready · Reading page"` or stale screenshots above `SessionChatInput`.
- **Cross-Turn Anti-Stale Isolation**: Separates `currentRunStep` (current live turn only) from `activeStep` (full history) and resets `useDesktopThumbnail` per `turnId` with `3.5s` timeout + PNG/JPEG/WEBP magic-byte validation.
- **Redesigned Adaptive `ComputerSheet`**: Removes the bulky `Live view | Steps` segmented bar in favor of a calm header (`X`, `My Kortix's computer`, compact `[🖥️ ▾]` menu), one adaptive central activity card (Browser Live + floating `Take control` pill with `4s` probe timeout + `4.5s` paint watchdog + honest `Last snapshot · View only` fallback, structured MCP `Arguments`/`Result` card, Terminal/Files cards), 2-line honest present/past tense description, and an interactive timeline scrubber (`• Live` strictly while live, `Jump to live` when scrubbed back, `Finished · X / Y` after completion without force-closing open sheets).
- **Zero Collateral Scope**: `SessionChatInput`, `Composer`, chat transcript layout, and backend remain completely untouched.
