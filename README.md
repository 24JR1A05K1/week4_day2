# week4_day2
# AI Image & Voice Generation Using Open-Source Tools

## Student Details
**Name:** B.Manasa Devi  
**Roll No:** 24JR1A05K1  
**Course:** Generative AI Internship – Week 1  
**Assignment Title:** Building AI-Generated Posters and Voice Assistants Using Open-Source Generative AI Tools

---

## Project Overview
This project demonstrates the use of open-source Generative AI tools for creating AI-generated posters, generating speech from text, and developing a simple voice assistant.

The project includes:
1. AI-generated marketing posters using text prompts.
2. Audio announcements generated from text.
3. A simple AI voice assistant that accepts text input, generates responses, and speaks the responses.

---

## Technologies Used
- Python
- Stable Diffusion
- gTTS (Google Text-to-Speech)
- playsound
- pyttsx3 (Optional)

---

## Project Structure

```
24JR1A05K1_B_Manasa_Devi_AI_Generation_Assignment/
├── Posters/
│   ├── poster1.png
│   ├── poster2.png
│   ├── poster3.png
│   ├── poster4.png
│   └── poster5.png
│
├── Audio/
│   ├── male_voice.mp3
│   ├── female_voice.mp3
│   └── expressive_voice.mp3
│
├── Voice_Assistant/
│   ├── assistant.py
│   └── requirements.txt
│
├── Report.pdf
└── README.md
```

---

## Features

### Part A: AI Poster Generation
- Created five text prompts for:
  - Education
  - Healthcare
  - Agriculture
  - Environment
  - Artificial Intelligence
- Generated posters in different styles:
  - Realistic
  - Cartoon
  - Cyberpunk
  - Minimalist
  - 3D Render

### Part B: AI Voice Generation
- Converted text into speech using gTTS.
- Generated:
  - Male voice
  - Female voice
  - Expressive voice
- Compared voice quality, clarity, and naturalness.

### Part C: AI Voice Assistant
The voice assistant:
1. Accepts text input.
2. Generates responses.
3. Converts responses to speech.
4. Plays the generated audio.

---

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Running the Voice Assistant

```bash
python assistant.py
```

Example:

**Input:**
```
What is Artificial Intelligence?
```

**Output:**
```
Artificial Intelligence is the simulation of human intelligence by machines.
```

The assistant also speaks the generated response.

---

## Conclusion
This project demonstrates practical applications of Generative AI by integrating AI-based image generation, text-to-speech synthesis, and a simple voice assistant using open-source tools.
