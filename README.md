# Voice Clone Translator Project

This project takes an English audio file, performs speaker diarization, transcribes the text, translates it into Hindi, 
and then generates Hindi speech with voice cloning using a reference sample voice.

## 🚀 Features
- Speaker diarization with **inaSpeechSegmenter**
- Transcription with **Whisper**
- Translation with **deep-translator**
- Voice cloning with **XTTS (TTS library)**
- Final merged Hindi audio output

## 📂 Project Structure
```
main.py                # Main script
requirements.txt       # Required dependencies
README.md              # Project documentation
```

## 🛠️ Setup Instructions

1. Clone or unzip the project.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Place your input files in the project root:
   - `End.10_audio.mp3` → English audio file
   - `ref_voice.wav` → Reference voice sample (1–2 sec clear audio)

## ▶️ Run the Script
```bash
python main.py
```

The output will be saved as:
```
clon.hin_xtts_cpu_output.wav
```

## 📌 Notes
- Whisper may take time depending on CPU speed (consider using GPU if available).
- Reference voice should be clean and clear for better cloning results.
- You can switch Whisper model (tiny, base, small, medium, large) depending on resources.

