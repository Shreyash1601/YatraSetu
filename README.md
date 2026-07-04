# 🏛️ YatraSetu AI
### Experience India Beyond Tourism

YatraSetu AI is an AI-powered cultural travel companion that transforms travel planning into immersive cultural experiences. Powered by **Google Gemini 2.5 Flash**, it generates personalized itineraries, AI travel summaries, heritage stories, hidden gem recommendations, authentic local cuisine suggestions, cultural events, and regional insights tailored to each traveler.

Unlike traditional travel planners, YatraSetu helps users discover the true essence of India through intelligent, context-aware recommendations that promote cultural immersion and responsible tourism.

---

## ✨ Features

- 🤖 AI-Powered Personalized Travel Planning
- 🌍 AI Travel Summary
- 🗺️ Personalized Multi-Day Itinerary Generator
- 💎 Hidden Gems Discovery
- 📖 AI Heritage Storytelling
- 🍲 Authentic Local Cuisine Recommendations
- 🎉 Cultural Events & Festivals
- 🏛️ Regional Customs & Cultural Insights
- 🔐 Secure Demo Authentication
- ⚡ Powered by Google Gemini 2.5 Flash

---

## 🛠️ Tech Stack

### Frontend
- Streamlit
- Python
- HTML/CSS

### Backend
- FastAPI
- Python

### AI
- Google Gemini 2.5 Flash API

### Deployment
- Render (Backend)
- Streamlit (Frontend)

---

## 📂 Project Structure

```
YatraSetu/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── prompts/
│   │   ├── services/
│   │   └── utils/
│   │
│   ├── run.py
│   └── requirements.txt
│
├── frontend/
│   ├── app.py
│   ├── auth.py
│   ├── api.py
│   ├── styles.py
│   ├── assets/
│   └── components/
│
└── README.md
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/your-username/YatraSetu.git
cd YatraSetu
```

---

### Backend Setup

```bash
cd backend

python -m venv venv

source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create `.env`

```env
GEMINI_API_KEY=YOUR_API_KEY
MODEL_NAME=gemini-2.5-flash
```

Run

```bash
python run.py
```

Backend runs at

```
http://localhost:8000
```

Swagger

```
http://localhost:8000/docs
```

---

### Frontend Setup

```bash
cd frontend

pip install -r requirements.txt
```

Update

```python
BASE_URL = "http://localhost:8000"
```

Run

```bash
streamlit run app.py
```

---

## 🔑 Demo Credentials

```
Username : judge1

Password : Yatra@123
```

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | /summary | AI Travel Summary |
| POST | /itinerary | Personalized Itinerary |
| POST | /hidden-gems | Hidden Places |
| POST | /story | AI Heritage Story |
| POST | /food | Local Cuisine |
| POST | /events | Cultural Events |
| POST | /culture | Regional Insights |

---

## 🤖 How Gemini is Used

Google Gemini 2.5 Flash serves as the intelligence engine behind YatraSetu AI. It analyzes user preferences—including destination, trip duration, budget, and interests—to generate personalized travel plans, cultural summaries, heritage stories, hidden attractions, local cuisine recommendations, and contextual travel insights in real time.

---

## 🎯 Problem Statement

Modern travel applications primarily focus on navigation and bookings, often overlooking the cultural richness and heritage of destinations.

YatraSetu bridges this gap by enabling travelers to:

- Discover hidden destinations
- Learn historical significance
- Experience authentic local cuisine
- Participate in cultural festivals
- Understand regional traditions
- Promote responsible tourism

---

## 🌟 Future Enhancements

- 🗺️ Google Maps Integration
- 🎙️ Voice-based AI Guide
- 🌐 Multilingual Support
- 📍 Live Event Discovery
- 📸 Image Recognition for Monuments
- 💬 AI Cultural Companion Chat
- 🧳 AI Packing Assistant
- 💰 Budget Estimator

---

## 👨‍💻 Team

**Project:** YatraSetu AI

Built for the **Google Gemini Hackathon**.

---

## 📜 License

This project is intended for educational and hackathon purposes.

---

## ❤️ Tagline

> **Experience India Beyond Tourism**