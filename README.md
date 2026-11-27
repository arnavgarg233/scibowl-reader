# SciBowl Reader

Buzzer practice for the National Science Bowl, in the style of [qbreader](https://www.qbreader.org). Questions appear word by word, <kbd>space</kbd> buzzes, and you type the answer.

## Features

- All 12,023 official high school sample questions (Sets 1-17), with NSB scoring and timing
- Filters by subject, difficulty and set, plus "unseen" and "missed" pools
- Math rendered with KaTeX; the 662 questions whose equations were images were transcribed to LaTeX by hand
- Read aloud by an AI voice that runs in the browser ([Kokoro](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX))
- Multiplayer rooms (`mp.html`) on Firebase Realtime Database

## Run

```bash
python3 -m http.server 8765
```

To rebuild the question data, run `tools/download.sh` (needs `pymupdf`). For multiplayer, put your Firebase web config in `js/firebase-config.js` and publish `database.rules.json` as the database rules.

## Data source

Questions are from the U.S. Department of Energy National Science Bowl. Reading pace follows qbreader's timing (MIT).

## License

MIT, see [LICENSE](LICENSE).
