# Jarvis Bangla

A Bengali + English Android assistant customization based on the open-source
[Jarvis Android project](https://github.com/judejulius/jarvis).

## Target configuration

- AI brain: Google Gemini (online)
- Voice: Bengali and English
- Operation: Hybrid — supported local commands and wake-word handling offline;
  Gemini-powered reasoning requires an internet connection.
- Target device: Motorola Moto G64 (12 GB RAM, 256 GB storage)
- Android application ID planned: `com.jarvis.assistant` (to be verified before release)

## Customization plan

1. Preserve the upstream Android assistant architecture and existing phone-control safeguards.
2. Add Bengali UI resources while retaining English.
3. Add and validate Bengali speech recognition support without removing English recognition.
4. Use Android system Bengali TTS when available; keep a clearly identified online voice fallback.
5. Keep local/offline commands available without network; route complex requests to Gemini when online.
6. Require explicit user opt-in for Accessibility-based screen reading and device control.
7. Clearly disclose before screen content is transmitted to a cloud AI provider.
8. Build and run unit tests, lint, and APK assembly before calling a release ready.

## Security

- Never commit Gemini API keys, signing keystores, passwords, or private credentials.
- Do not enable sensitive actions (sending messages, deleting data, payments, or security changes)
  without user confirmation.
- Offline support depends on the validated local speech models and the phone's installed
  Android language/TTS data; it does not mean Gemini works without internet.

## Upstream and licensing

This project is intended as a derivative customization of
[judejulius/jarvis](https://github.com/judejulius/jarvis). The upstream project is
licensed under GPL-3.0-only. Before distributing a derivative build, include the
required license and notices and make the corresponding source available under the
applicable GPL terms.

## Development status

This repository is initialized with the project scope and implementation checklist.
The Android source has not yet been copied or customized, and no APK has been built.


## Source import

The repository includes a GitHub Actions workflow to import the upstream Android source. Check the Actions tab for the import result before building.
