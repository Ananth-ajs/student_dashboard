# 🎓 AI-Based Student Performance Dashboard

A full-stack web application designed to manage, analyze, and visualize student academic performance using a role-based system with AI-driven performance prediction.

---

## 📌 Project Overview

The AI-Based Student Performance Dashboard is a web-based application developed to help educational institutions manage student academic records efficiently. The system allows administrators to enter and update student data, while students can securely log in to view their academic performance and AI-based predictions. The application is designed using modern web technologies and deployed on a cloud platform for real-time accessibility.

---

## ✨ Key Features

- Secure login system for Admin and Students  
- Role-based access control  
- Admin dashboard for managing student details and marks  
- Student dashboard for viewing academic performance  
- AI-based performance prediction (Excellent / Good / Average / Needs Improvement)  
- Cloud deployment with public access URL  

---

## 🛠️ Technologies Used

**Frontend**
- HTML
- CSS
- JavaScript

**Backend**
- Python
- Flask

**Database**
- SQLite

**AI Logic**
- Rule-based performance prediction

**Deployment**
- Render (Cloud Platform)
- Gunicorn (WSGI Server)

---

## 📂 Project File Structure

student-dashboard/
│
├── app.py
├── students.db
├── requirements.txt
├── Procfile
│
├── templates/
│ ├── login.html
│ ├── admin.html
│ └── dashboard.html
│
├── static/
│ ├── css/
│ │ ├── login.css
│ │ ├── admin.css
│ │ └── dashboard.css
│ │
│ ├── js/
│ │ ├── login.js
│ │ ├── admin.js
│ │ └── dashboard.js
│ │
│ └── image/
│ ├── college-logo.png
│ ├── left_panel_bg.png
│ └── profile_icon.png


---

## 🚀 Live Demo

🔗 **Deployed Application:**  
https://student-dashboard-mq0r.onrender.com  

*(Note: Free Render instance may take a few seconds to wake up)*

---

## 🔐 User Roles

**Admin**
- Login and manage student details
- Enter attendance, assignments, and marks

**Student**
- Login securely
- View academic performance and AI-based prediction

---

## 🤖 AI-Based Performance Prediction

The system analyzes attendance percentage, assignment completion, and average examination marks to predict student performance. Based on predefined rules, students are categorized as Excellent, Good, Average, or Needs Improvement.

---

## 📦 How to Run Locally

```bash
git clone https://github.com/a-vijay-anand/student-dashboard.git
cd student-dashboard
pip install -r requirements.txt
python app.py

                                                                                                                                                                                    Author

                                                                                                                                                                                    Vijay Anand
                                                                                                                                                                                    M.Tech – Artificial Intelligence & Data Science 
                                                                                                                                                                                    Student Performance Dashboard Project
