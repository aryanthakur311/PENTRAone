# 🌱 PENTRAone – Empowering Rural Communities

**An Integrated Digital Platform for Rural Community Development**

PENTRAone is a Django-based web platform designed to empower rural communities by bringing essential services, educational resources, healthcare assistance, agricultural information, women's skill development, and government schemes together in one place.

The platform aims to improve access to information, promote digital awareness, and create opportunities for rural students, farmers, women, and unemployed individuals.

---

## 🎯 Project Objectives

- Provide accessible digital education and learning resources.
- Support farmers with agricultural information and AI-powered assistance.
- Improve healthcare awareness and access to healthcare information.
- Promote women's empowerment through income-generating skills.
- Make government scheme information easier to discover.
- Support multilingual access for diverse rural communities.

## 🚀 Key Modules

### 1. 📚 Education
- Student and teacher learning interfaces.
- Class-wise and subject-wise learning resources.
- Chapter and lesson-based educational content.
- AI-powered educational chatbot.
- Online tests and assessments.
- Student learning resources and exam preparation.

### 2. 🏥 Healthcare
- AI-powered healthcare chatbot.
- Women's health awareness.
- Mental and emotional health resources.
- Disability care and awareness.
- Health report and prescription OCR functionality.
- Nearby healthcare centres.
- Emergency helpline information.
- General health awareness resources.

### 3. 🌾 Agriculture
- Crop information and farming resources.
- Crop problem identification.
- Weather information using Open-Meteo.
- AI-powered Scan & Ask functionality.
- Multilingual farming assistance.

### 4. 👩‍💼 Women's Skills & Empowerment
- Tailoring.
- Papad and pickle making.
- Candle making.
- Beauty and Mehendi.
- Handmade crafts.
- Soap making.
- Interactive quizzes and business guidance.

### 5. 🏛️ Government Schemes
- Search and browse government schemes.
- Scheme categories and details.
- Eligibility criteria and benefits.
- Required documents.
- Application procedures.
- Official government portal links.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web application framework |
| HTML5 | Webpage structure |
| CSS3 | Styling and layouts |
| JavaScript | Frontend interactions |
| SQLite | Development database |
| Django ORM | Database operations |
| Gemini API | AI-powered assistance |
| Open-Meteo API | Weather information |

## 🌐 Multilingual Support

PENTRAone aims to make digital services accessible through multiple Indian languages:

- English
- Hindi
- Marathi
- Tamil
- Telugu
- Kannada
- Gujarati
- Bengali
- Rajasthani

## 📁 Project Structure

```text
PENTRAone/
│
├── accounts/
├── agriculture/
├── chatbot/
├── dashboard/
├── education/
├── government_schemes/
├── health_reports/
├── healthcare/
├── home/
├── women_skills/
│
├── education/voice_engine/
├── models/
├── dataset/
├── static/
├── templates/
├── media/
├── videos/
│
├── pentraone/
│   └── settings.py
│
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10 or compatible version
- pip
- Git
- VS Code (recommended)

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd PENTRAone
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file in the project root and configure the required API credentials.

Never upload API keys or secret credentials to GitHub.

### 7. Apply database migrations

```bash
python manage.py migrate
```

### 8. Start the development server

```bash
python manage.py runserver
```

Open the following address in your browser:

```text
http://127.0.0.1:8000/
```

## 🔐 Security

- API keys and sensitive credentials should be stored in environment variables.
- Environment files are excluded from Git tracking.
- Production deployment requires appropriate security settings.

## 🎯 Target Users

- Rural students
- Farmers
- Women seeking skill development
- Unemployed individuals
- Rural families and communities

## 🌍 Vision

Our vision is to bridge the digital divide between rural and urban communities by providing accessible technology-driven solutions that support education, healthcare, agriculture, entrepreneurship, and social development.

**PENTRAone – One Platform, Multiple Opportunities, Empowering Rural India.**

---

## 👨‍💻 Project Information

**Project Name:** PENTRAone  
**Project Type:** Web-Based Rural Community Empowerment Platform  
**Framework:** Django  
**Language:** Python  

**Developed with the vision of making essential digital services accessible to rural communities.**
