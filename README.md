# 🎙️ Voice Assistant using Python

## 📌 Project Overview

This project is a simple voice-based assistant built using Python. It can recognize voice commands, respond using text-to-speech, perform web searches, open applications, and even solve basic calculations using WolframAlpha.

The assistant interacts with the user through voice input and audio output, making it a basic implementation of a personal AI assistant.

---

## 🚀 Features

* 🎤 Speech Recognition (via microphone)
* 🔊 Text-to-Speech response
* 🌐 Web searching (Google, YouTube, Wikipedia)
* 🧮 Perform calculations using WolframAlpha API
* 💻 Open desktop applications (Chrome, Word, Excel, Firefox)
* 🤖 Basic conversational responses

---

## 🛠️ Technologies Used

* Python
* SpeechRecognition
* pyttsx3
* gTTS (Google Text-to-Speech)
* playsound
* Selenium
* WolframAlpha API

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/voice-assistant.git
cd voice-assistant
```

### 2. Install required packages

```bash
pip install pyttsx3 SpeechRecognition playsound gTTS selenium wolframalpha pyaudio
```

⚠️ Note: Installing `pyaudio` may require additional steps depending on your OS.

---

## 🔑 Setup

### 1. WolframAlpha API

* Create an account at [https://developer.wolframalpha.com/](https://developer.wolframalpha.com/)
* Get your APP ID
* Replace:

```python
app_id = "WOLFRAMALPHA_APP_ID"
```

with your actual API key.

### 2. WebDriver Setup (Selenium)

* Download Firefox WebDriver (GeckoDriver)
* Add it to your system PATH

---

## ▶️ How to Run

```bash
python your_script_name.py
```

---

## 💡 How It Works

1. The assistant asks for your name.
2. It listens to your voice input using the microphone.
3. Converts speech to text using Google Speech Recognition.
4. Processes the command:

   * Searches web
   * Opens apps
   * Answers queries
5. Responds using audio output.

---

## 📂 Project Structure

```
voice-assistant/
│── main.py
│── README.md
```

---

## ⚠️ Limitations

* Requires internet connection for speech recognition and TTS
* Works best with clear audio input
* Application paths are system-specific (may need modification)

---

## 🔮 Future Improvements

* Add GUI interface
* Improve NLP understanding
* Add more commands and integrations
* Cross-platform compatibility

---

## 🙌 Acknowledgements

* Google Speech Recognition API
* WolframAlpha
* Open-source Python libraries
