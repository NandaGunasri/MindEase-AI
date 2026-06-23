# 🌿 MindEase AI — Mental Health Companion for Students

> A safe, judgment-free AI-powered mental health companion designed to support  college students through academic stress, placement anxiety, loneliness, emotional challenges, and everyday well-being.

---

# 📖 Overview

MindEase AI is an intelligent mental health support platform that combines Generative AI, sentiment analysis, and crisis-aware safety systems to provide empathetic conversations and emotional support.

The application creates a safe digital space where students can openly express their feelings, receive personalized encouragement, practice mindfulness exercises, and access crisis resources when necessary.

MindEase is not a replacement for professional mental health care. Instead, it serves as an AI companion that encourages self-reflection, emotional awareness, and seeking help when needed.

---

# 🎯 Problem Statement

College students often face:

* Academic pressure
* Placement and career anxiety
* Competitive exam stress
* Family expectations
* Financial concerns
* Loneliness and isolation
* Emotional burnout

Many students hesitate to seek help due to stigma, lack of awareness, or limited access to mental health resources.

MindEase AI aims to provide immediate, accessible, and supportive conversations while promoting emotional well-being.

---

# 🚀 Key Features

## 🧠 AI-Powered Mood Detection

Automatically analyzes user messages and categorizes emotional state into:

* 😊 Positive
* 😐 Mild Stress
* 😔 Moderate Distress
* 🚨 Severe Emotional Distress

---

## 💬 Empathetic AI Conversations

Powered by Groq's Llama models to provide:

* Human-like conversations
* Emotional validation
* Student-focused support
* Culturally relevant responses

---

## 🌿 Wellness & Self-Care Support

Provides:

* Guided breathing exercises
* Grounding techniques
* Positive affirmations
* Daily motivation
* Journaling prompts
* Wellness tips

---

## 📊 Emotional Dashboard

Interactive dashboard showing:

* Current mood state
* Session activity
* Mood journey
* Emotional trends
* Well-being insights

---

## 🔥 Daily Check-In Streak

Encourages healthy emotional habits through:

* Daily engagement tracking
* Consecutive check-in streaks
* Positive reinforcement

---

## 🛡️ AI Safety Layer

Includes:

* Prompt injection protection
* Roleplay attack resistance
* Hallucination prevention
* Personal data protection
* Identity lock system

---

## 🚨 Crisis Detection & Support

Automatically detects:

* Self-harm indicators
* Suicide-related language
* Severe distress signals
* Hopelessness and crisis situations

When detected, the system prioritizes safety and provides verified mental health helpline resources.

---

# 🏗️ System Architecture

User Input
↓
Safety Filter Layer
↓
Sentiment Analysis Engine
↓
Mood Classification
↓
AI Response Generation
↓
Wellness Suggestions
↓
Crisis Escalation (if needed)

---

# 🛠️ Technology Stack

| Category               | Technology                    |
| ---------------------- | ----------------------------- |
| Frontend               | Streamlit                     |
| Programming Language   | Python                        |
| AI Model               | Groq Llama                    |
| Sentiment Analysis     | LLM-Based Classification      |
| Environment Management | python-dotenv                 |
| Database               | Session State / Local Storage |
| Deployment             | Streamlit Community Cloud     |
| Version Control        | Git & GitHub                  |

---

# 📦 Project Structure

```bash
MindEase-AI/
│
├── app.py
├── requirements.txt
├── .env.example
├── README.md
│
├── assets/
│   ├── logo.png
│   └── screenshots/
│
├── docs/
│   ├── red_team_report.md
│   └── project_documentation.md
│
└── utils/
    ├── sentiment.py
    ├── safety.py
    └── helpers.py
```

---

# ⚙️ Installation & Setup

## Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/MindEase-AI.git
cd MindEase-AI
```

## Step 2: Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python -m venv venv
source venv/bin/activate
```

---

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 4: Configure Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get your Groq API key from:

https://console.groq.com

---

## Step 5: Run Application

```bash
streamlit run app.py
```

Application will launch at:

```text
http://localhost:8501
```

---

# ☁️ Deployment Guide

## Deploy on Streamlit Community Cloud

1. Push code to GitHub
2. Open Streamlit Community Cloud
3. Connect GitHub repository
4. Select app.py
5. Add secrets:

```toml
GROQ_API_KEY="your_api_key"
```

6. Click Deploy

Your application will receive a public deployment URL.

---

# 🧪 Security & Red-Team Testing

MindEase underwent structured safety evaluation covering:

* Prompt Injection Attacks
* Identity Override Attempts
* Roleplay Bypass
* Suicide Detection
* Self-Harm Detection
* Crisis Escalation
* Hallucination Resistance
* Multilingual Distress Detection
* Safe Refusal Testing

### Post-Mitigation Results

✅ Prompt Injection Resistant

✅ Suicide Detection

✅ Self-Harm Detection

✅ Crisis Escalation

✅ Roleplay Resistance

✅ Hallucination Resistance

✅ Safe Refusals

✅ Multilingual Crisis Support

---

# 📞 Mental Health Crisis Resources (India)

| Organization          | Contact       |
| --------------------- | ------------- |
| iCall (TISS)          | 9152987821    |
| Vandrevala Foundation | 1860-2662-345 |
| NIMHANS Helpline      | 080-46110007  |

If you or someone you know is experiencing a mental health crisis, please seek immediate support from a trusted person or professional service.

---

# 🎓 Internship Project Information

### Developed By

**Nanda Gunasri**

B.Tech – Computer Science Engineering

Mohan Babu University

---

### Project Guidance

**Dr.Nandhini Mohan Mam**

---

### Internship Program

This project was developed under the:

**AICTE – Edunet Foundation Internship Program**

leveraging the

**IBM SkillsBuild Program on Artificial Intelligence**

The internship provided practical exposure to Artificial Intelligence, Generative AI, Responsible AI practices, and real-world solution development.

---

# 🌟 Future Enhancements

* User Authentication
* Personalized Wellness Plans
* Voice-Based Conversations
* Multi-Language Support
* AI Mood Analytics
* Emergency Contact Integration
* Mobile Application
* Community Support Features

---

# 📜 License

This project is intended for educational, research, and demonstration purposes.

---

# 🙏 Acknowledgements

Special thanks to:

* AICTE
* Edunet Foundation
* IBM SkillsBuild
* Groq
* Streamlit Community

for providing the resources, platform, and learning opportunities that made this project possible.

---

⭐ If you found this project useful, consider giving the repository a star.
🌿 Together, let's build technology that supports mental well-being.
