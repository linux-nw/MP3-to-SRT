# MP3-to-SRT

**Status:** ✅ Completed (learning project)

Small desktop app that converts MP3, WAV or M4A files into SRT subtitles with one word per timestamp (Python, Whisper, Tkinter). Meant for learning, not for production use.

**Name:** The name says what it does: MP3 in, SRT out.

---

## Usage

1. Install Python 3 and the packages `whisper` and `srt` (optionally `pydub`).
2. Run `python MP3_to_SRT.py`.
3. Pick an audio file and an output folder, then generate the SRT.

Accuracy depends on the Whisper model and the audio quality. Punctuation and special characters are stripped from the words.

---

## Repo structure

```
MP3_to_SRT.py   the whole app
```

---

## Privacy

Runs completely locally, no backend.

---

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Personal and non-commercial use is free. For commercial use, please get in touch.