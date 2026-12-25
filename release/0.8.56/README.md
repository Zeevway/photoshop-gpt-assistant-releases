# GPT Photoshop Assistant 0.8.56

Windows Photoshop plugin release for Photoshop 2026 and newer.

## Downloads

- [Windows installer](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.56/GPT-Photoshop-Assistant-0.8.56-Setup.exe)
- [CCX package](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.56/GPT-Photoshop-Assistant-0.8.56.ccx)
- [Engine ZIP](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.56/GPT-Photoshop-Assistant-0.8.56-Engine.zip)
- [SHA-256 file](https://github.com/Zeevway/photoshop-gpt-assistant-releases/releases/download/v0.8.56/GPT-Photoshop-Assistant-0.8.56-Setup-SHA256.txt)

## 0.8.56 changes

- Added provider capability admission for precise image edits and masks.
- Preserved Photoshop selection masks and frozen source boundaries for precise placement.
- Retained full decoded candidates for manual placement when automatic review cannot approve a result.
- Added result and failure previews with placement evidence.
- Keeps automatic placement only after the safety and visual review gates pass.

## Checksums

- Setup SHA-256: $setupHash
- CCX SHA-256: $ccxHash
- Engine ZIP SHA-256: $engineHash

Source code is maintained in the [private source repository](https://github.com/Zeevway/photoshop-gpt-assistant).

## Installation

Close Photoshop before running the installer. The installer requests administrator confirmation and preserves existing API configuration and engine data.
