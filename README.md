# 🎵 Moodify - Music Recommendation System

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Flask](https://img.shields.io/badge/Flask-WebApp-black)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-RandomForest-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📌 Overview
**Moodify** is an AI-powered Music Recommendation System that predicts a user's mood based on daily lifestyle inputs and recommends personalized songs along with motivational messages.

It combines **Machine Learning + Emotion Understanding + Music Recommendation** to improve user experience and emotional well-being.

---

## 🚀 Live Demo
👉 **[Click Here to View Live Project](https://mood-based-music-recommendation-system-4gjq.onrender.com/)**  

---

## 🤖 How It Works
- User enters inputs like sleep hours, screen time, activity, etc.
- AI model predicts the user's mood using **Random Forest Classifier**
- Based on mood:
  - 🎶 Songs are recommended
  - 💬 Motivational message is shown
- Songs are fetched using Spotify track IDs

---

## 📊 Dataset Features
- sleep_hours  
- screen_time  
- activity  
- time_of_day  
- mood_scale  
- social_preference  
- mood (target label)

---

## 🧠 Machine Learning Model
- **Algorithm**: Random Forest Classifier  
- **Accuracy**: ⭐ 92%  
- **Encoders Used**:
  - OrdinalEncoder (categorical features)
  - LabelEncoder (target labels)

---

## 🛠️ Tech Stack
- 🐍 Python  
- 📊 Pandas, NumPy  
- 🤖 Scikit-learn  
- 🌐 Flask  
- 🎨 HTML, CSS, JavaScript  

---

## 🎵 Features
- AI-based mood prediction  
- Personalized music recommendation  
- Spotify track integration  
- Motivational messages  
- Simple and clean UI  

---

## 📂 Project Structure

Moodify/

├── model.py              # ML model training & prediction  
├── music.csv             # Music dataset  
├── mood.csv              # Mood dataset  
├── app.py                # Flask backend  

├── templates/            # HTML files (Frontend pages)  
│   ├── index.html  
│   └── result.html  

└── static/               # CSS & JavaScript files  
    ├── style.css  
    └── script.js  

---

## 🚀 Future Improvements
- 🎧 Spotify API integration (real-time songs)  
- 📈 Mood tracking over time  
- 🗣️ Voice/Text-based mood detection  
- 🎨 Better UI/UX design  

---

## 📌 Model Performance
- Accuracy achieved: **92%**
- Evaluated using classification metrics & confusion matrix

---

## 💡 Conclusion
Moodify demonstrates how **Artificial Intelligence can understand human emotions and enhance them through music**.  
It is a simple yet powerful combination of **Machine Learning + Emotional Intelligence + Web Development**.

---

## 👨‍💻 Developer
Built as a Machine Learning + Web Development project focused on emotion-based music recommendation.

---

⭐ If you like this project, don't forget to star the repository!
