# Bengali + English implementation plan

## Confirmed target

- AI provider: Google Gemini (OpenAI-compatible endpoint already present upstream).
- Voice interaction: Bengali and English.
- Runtime: Hybrid.
- Device target: Motorola Moto G64, 12 GB RAM, 256 GB storage.

## Bengali offline speech recognition

The upstream sherpa-onnx project now publishes a streaming Bengali Zipformer model:
- Model: `sherpa-onnx-streaming-zipformer-bn-vosk-2026-02-09`
- Runtime: sherpa-onnx OnlineRecognizer / transducer.
- Model package: approximately 90 MB (encoder, decoder, joiner and BPE vocabulary).
- Model page: https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html

The app currently uses a single English streaming recognizer in `VoiceInput.kt`.
A safe implementation must add a separate Bengali recognizer/model profile and route audio
according to the selected speech language. It must not feed Bengali model files into the
English recognizer or silently break the existing English path.

## Implementation sequence

1. Import the complete upstream Android source and retain upstream license/notice files.
2. Add Bengali model metadata, download/checksum verification and storage under app-private files.
3. Add a Bengali OnlineRecognizer alongside the existing English recognizer.
4. Add a persisted Bengali / English voice-language choice and update Settings UI/resources.
5. Add Bengali fast-command phrases incrementally, with unknown commands passed to Gemini.
6. Use Android system Bengali TTS when a Bengali voice is installed; otherwise offer an explicitly
   configured cloud TTS fallback. Keep Kokoro as the English on-device voice.
7. Keep local wake-word and supported phone commands usable offline. Gemini reasoning requires
   internet unless a separate local LLM is configured.
8. Require confirmation for sensitive actions and explicit opt-in before screen content is sent
   to a cloud provider.
9. Run unit tests, lint and APK assembly on JDK 17 / Android SDK 35 before release.

## Important limitations

- The Bengali ASR model is an offline speech-to-text model; it does not provide Bengali TTS.
- Gemini is not available offline.
- The upstream wake phrase detector is currently English-oriented; Bengali speech commands can
  still be used after the wake phrase or by tapping the microphone.
- No APK is considered release-ready until build and device tests pass.

## Licensing

Upstream Jarvis is GPL-3.0-only. Preserve its license and notices and publish corresponding
source for derivative distributions under the applicable GPL terms.
