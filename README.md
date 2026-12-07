# Say It Again

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Shadow a line out loud until it sounds like yours.

**Live app:** https://knu-acc3.github.io/say-it-again/

![Say It Again screenshot](docs/screenshot.png)

## What it does

1. Pick a line from a level: warm-up, everyday, travel, work or tricky sounds.
2. Hear a reference reading from a Pollinations voice.
3. Record your take, or upload a clip if you have no microphone.
4. See a word-by-word result: green words landed, amber words came out as
   something else, red struck-through words were dropped.
5. Read one concrete coaching tip written for that attempt.
6. Try again, hear yourself, or move to the next line. The best score per line
   is kept in local storage.

The sample clip in `demo/sample.wav` reads the warm-up line with one word
changed on purpose, so the diff and the coaching are visible without a
microphone.

## How it uses Pollinations

| Step | Model | Endpoint |
|---|---|---|
| Read the line aloud | `openai/tts-1` (`nova`) | `GET /audio/{text}` |
| Transcribe the take | `microsoft/mai-transcribe-2`, falling back to `openai/gpt-transcribe` | `POST /v1/audio/transcriptions` |
| One coaching tip | `openai/gpt-5.4-nano` | `POST /v1/chat/completions` |

All default models are **not paid-only**, so a visitor whose balance is Quest
credit can use the whole loop. Sign-in uses the
[`<polli-connect>` drop-in](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md#-drop-in-button-no-build-step),
with `budget="1"` and `expiry="1"`. No App Key, no pasted keys.

Word alignment is a small Needleman–Wunsch diff over normalised words, so the
score and the highlights come from the transcript itself, not from a second
model.

## Privacy

Audio is sent to Pollinations only for the transcription request. This page
does not store the audio or upload it anywhere else; the recording lives in the
tab until you replace it. The access key is kept in `sessionStorage` by
Pollinations Connect and disappears when the tab closes. Best scores stay in
`localStorage` on your device.

## Run locally

Any static server works. The microphone needs `localhost` or HTTPS:

```sh
python3 -m http.server 8901
# open http://127.0.0.1:8901/
```

No build step, no dependencies, one HTML file plus a sample WAV.

## Browser support

Recording uses `MediaRecorder`; without it, the upload and sample paths still
work. Audio is decoded and converted to 16 kHz mono WAV in the browser before
transcription, which keeps the upload small and works across Chrome, Safari and
Firefox.

## License

MIT
