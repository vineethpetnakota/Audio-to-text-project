# AI Audio Transcription & Question Extractor

A powerful, end-to-end Python tool that uses **OpenAI's Whisper** model to transcribe audio files into text with high accuracy. Beyond simple transcription, this tool intelligently extracts questions and generates time-stamped logs, making it perfect for analyzing interviews, lectures, or meetings.

---

## 💡 Overview

This project provides a seamless "one-cell" experience in Google Colab to convert speech into structured text. By using the **Whisper** model, it goes beyond basic speech-to-text by supporting multiple languages, providing precise timestamps, and identifying key questions asked throughout the audio.

---

## ✨ Key Features

* **OpenAI Whisper Integration**: Uses state-of-the-art AI for transcription that understands context, accents, and technical terms.
* **Question Extraction**: Automatically identifies and pulls out questions from the transcript for quick review.
* **Smart Timestamps**: Generates `[hh:mm:ss]` markers for every segment, allowing you to find specific moments in the original audio easily.
* **Multi-Model Support**: Easily switch between `tiny`, `base`, `small`, `medium`, and `large` models depending on your need for speed vs. accuracy.
* **Automated Environment Setup**: Automatically installs all necessary dependencies (FFmpeg, Whisper, Torch) directly within the notebook.

---

## ⚙️ How It Works

1. **Environment Setup**: The script checks for and installs `ffmpeg` (for audio processing) and the `whisper` library.
2. **Audio Upload**: You can upload any common audio format directly to the Colab environment.
3. **AI Transcription**: The Whisper model processes the audio, utilizing GPU acceleration (if available) to convert speech to text.
4. **Post-Processing**:
* The text is formatted into readable paragraphs.
* Timestamps are attached to each dialogue segment.
* A specialized regex filter extracts sentences ending in question marks.


5. **Output**: The tool provides a full transcript and a summarized list of questions found.

---

## 🛠️ Built With

* **OpenAI Whisper**: For the core AI transcription engine.
* **FFmpeg**: For handling and decoding various audio file formats.
* **PyTorch**: For high-performance model inference.
* **Google Colab**: Optimized for a cloud-based, zero-setup user experience.
* **Tqdm**: For displaying real-time progress bars during processing.

---

### Author

**Vineeth Petnakota**

* **GitHub**: [@vineethpetnakota]

---

