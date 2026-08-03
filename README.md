# RadCamOBS Releases

Binary-only release assets and update manifests for the RadCamOBS OBS plugin.

## Stable Windows channel

- Platform: Windows x64
- OBS compatibility target: OBS Studio 32.2.1
- Manifest: `stable/windows-x64.json`
- Install scope: current Windows user
- Audio: not included

The plugin downloads updates over HTTPS, verifies every file's exact size and
SHA-256 digest, stages the update, and installs it only after OBS closes.

These test-channel Windows binaries are not Authenticode-signed. Windows may
show a reputation warning. Code signing remains required before a public
customer release.
