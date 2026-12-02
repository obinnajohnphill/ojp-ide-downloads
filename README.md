# OJP IDE downloads

Official desktop downloads for **OJP IDE** by [OJP Applications Ltd](https://ojpapps.com).

OJP IDE is a focused desktop development environment with a fast editor,
workspace search, Git, an integrated terminal, language intelligence and
review-first coding agents. Use local Ollama models or bring your own API key for
OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek or a custom
OpenAI-compatible endpoint. Every proposed change is shown as a file-by-file diff
and nothing is written without approval.

- Product page: <https://ojpapps.com/ojp-ide/>
- Privacy policy: <https://ojpapps.com/ojp-ide/privacy>
- Latest release: <https://github.com/obinnajohnphill/ojp-ide-downloads/releases/latest>

![OJP IDE workspace in OJP Midnight](screenshots/01-workspace-dark.png)

![Review-before-apply coding agent](screenshots/03-agent-review.png)

![OJP IDE agent settings with API-key cloud providers](screenshots/04-agent-settings.png)

![OJP IDE integrated terminal opened from the Activity Bar](screenshots/05-terminal.png)

![OJP IDE daylight theme](screenshots/02-workspace-light.png)

## Download OJP IDE 1.1.1

All files are attached to the [v1.1.1 release](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/tag/v1.1.1).

| Platform | File | Notes |
| --- | --- | --- |
| macOS (Universal) | [OJP-IDE-1.1.1-universal.dmg](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/OJP-IDE-1.1.1-universal.dmg) | Recommended for current Macs; Apple Silicon + Intel |
| macOS (Apple Silicon) | [OJP-IDE-1.1.1-arm64.dmg](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/OJP-IDE-1.1.1-arm64.dmg) | arm64 |
| macOS (Intel) | [OJP-IDE-1.1.1-x64.dmg](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/OJP-IDE-1.1.1-x64.dmg) | x86_64 |
| Windows x64 | [OJP-IDE-1.1.1-x64-portable.exe](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/OJP-IDE-1.1.1-x64-portable.exe) | Portable, no installer |
| Linux x64 | [OJP-IDE-1.1.1-x86_64.AppImage](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/OJP-IDE-1.1.1-x86_64.AppImage) | `chmod +x`, then run |
| Linux x64 (Debian/Ubuntu) | [OJP-IDE-1.1.1-amd64.deb](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/OJP-IDE-1.1.1-amd64.deb) | `sudo apt install ./OJP-IDE-1.1.1-amd64.deb` |

ZIP archives for macOS are available on the same release. Checksums, signing
status and platform notes are in
[BUILD-INFO.txt](https://github.com/obinnajohnphill/ojp-ide-downloads/releases/download/v1.1.1/BUILD-INFO.txt).

## Install notes

- **macOS:** open the DMG and drag **OJP IDE** into **Applications**. The current
  builds are ad-hoc signed and not notarized. If macOS reports that it cannot
  verify OJP IDE, run `xattr -dr com.apple.quarantine "/Applications/OJP IDE.app"`
  or use **System Settings → Privacy & Security → Open Anyway**. Developer ID
  signing and notarization require Apple credentials that are not available for
  this build.
- **Windows:** run the portable EXE. It is unsigned, so SmartScreen may warn. A
  signed NSIS installer and Microsoft Store package require a native Windows
  runner and signing credentials and are not part of this release.
- **Linux:** run the AppImage after `chmod +x`, or install the `.deb` with `apt`.

## Requirements

- macOS 12 or later, Windows 10/11 x64, or a modern x64 Linux distribution.
- 4 GB RAM recommended.
- Git is required only for source-control features.
- Ollama is optional for local agents. Cloud agents need an API key from the
  selected provider.
- Internet access is used only for configured cloud providers and external
  tooling; the editor, terminal, Git and bundled language servers run locally.

## Agent providers

| Provider | Connection |
| --- | --- |
| Ollama | Local endpoint, default `http://127.0.0.1:11434` |
| OpenAI | API key |
| Anthropic Claude | API key |
| Google Gemini | API key |
| OpenRouter | API key |
| DeepSeek | API key |
| Custom OpenAI-compatible | API key + base URL |

API keys are stored locally with the operating system credential store. They are
never returned to the renderer, written to settings in plain text or sent to OJP.
Agent context is explicit: only files shown in the context chips are shared, and
secret files are excluded. See the [privacy policy](https://ojpapps.com/ojp-ide/privacy).

## Verification

- Unit tests, typecheck, production build and packaged Electron E2E pass.
- A real multi-file agent run was verified end-to-end through a local
  OpenAI-compatible mock provider: key storage, model discovery, read/edit
  actions, review and apply.
- Linux AppImage and deb were built and launched in an Ubuntu 22.04 x64 container.
- Windows portable EXE was cross-built but is not runtime-tested here.
- macOS universal and arm64 builds were launched and tested on Apple Silicon.
  The Intel slice was codesign/architecture-checked but not launched because
  Rosetta is not installed on the build machine.

## Support

- Website: <https://ojpapps.com>
- Contact: <https://ojpapps.com/contact.html>
- Email: <hello@ojpapps.com>

OJP IDE is licensed under the MIT License. Third-party components and language
servers retain their own licences and privacy terms.

© 2026 OJP Applications Ltd.
