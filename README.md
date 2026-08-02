# 🗓️ Intelligent Timetable Generator — Genetic Algorithm

> An AI-powered automated scheduling system for colleges and universities. Generates conflict-free, optimized timetables using a **Genetic Algorithm** — respecting subject priorities, teacher constraints, and institutional schedules.

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![MySQL](https://img.shields.io/badge/MySQL-5.x-4479A1?style=flat&logo=mysql&logoColor=white)](https://mysql.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

---

## 📸 Screenshots

### 🏠 Landing Page — Hero & Features
![Landing Page Hero](demos/6.png)
![Landing Page Features & How It Works](demos/7.png)

### 🔐 Authentication
![Login Page — Split Screen](demos/3.png)
![Register Institution](demos/2.png)

### 📊 Admin Dashboard
![School Dashboard with Stats & Management Cards](demos/8.png)

### 📚 Curriculum & Staff Management
![Curriculum & Classes Manager](demos/13.png)

### ⏰ Timings Configuration (Dark Mode)
![School Timings with Live Preview](demos/10.png)

### 🪄 AI Timetable Wizard
![Generate Schedule — Subject Priorities](demos/9.png)

### 📅 Generated Timetable
![Final Timetable — Color-coded Grid](demos/11.png)

### 👨‍🎓 Student Access Portal
![Student Timetable Lookup](demos/4.png)
![Student Timetable Result — Color-coded](demos/5.png)

### 📱 Mobile Responsive (Student View)
![Mobile View — Student Access](demos/1.png)

---

## 🚀 Getting Started

Follow these steps to set up the project on your local machine.

### 1. Clone the Repository
```bash
git clone https://github.com/RoshanMundekar/Intelligent-Timetable-Generator-with-Genetic-Algorithm
cd Intelligent-Timetable-Generator-with-Genetic-Algorithm
```

### 2. Prerequisites
- Python 3.8+
- MySQL Server 5.x / 8.x

### 3. Virtual Environment (Recommended)
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Environment Variables (.env)
The application requires several environment variables for database connectivity and security.
- Create a file named `.env` in the root directory.
- Use `.env.example` as a template.
- **Note:** Ensure you configure your database credentials correctly in this file.

Example `.env` content:
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=timetable_db
DB_PORT=3306
SECRET_KEY=your_random_secret_key
```

### 6. Database Setup
1. Open your MySQL client (e.g., MySQL Workbench or Command Line).
2. Create a database named `timetable_db`.
3. Import the database schema:
   ```bash
   mysql -u root -p timetable_db < "00 its sql SQL/01 schema.sql"
   ```
4. *(Optional)* Seed sample data:
   ```bash
   mysql -u root -p timetable_db < "00 its sql SQL/02 run_queries.sql"
   ```

### 7. Run the Application
```bash
python app.py
```
After running, the server will be available at **`http://127.0.0.1:5000`**

> 💡 **Default test credentials:** username: `test` / password: `test`

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Flask (Python) — Blueprints, Sessions |
| **Algorithm** | Genetic Algorithm (custom implementation) |
| **Database** | MySQL with connection pooling |
| **Frontend** | Tailwind CSS + Font Awesome + Vanilla JS |
| **Fonts** | Inter + Plus Jakarta Sans (Google Fonts) |

---

## ✨ Key Features

- 🧬 **Genetic Algorithm Scheduler** — Automatically evolves an optimal timetable in under 10 seconds
- 🚫 **Zero Conflicts** — Prevents teacher double-bookings and class overlaps
- 🎚️ **Subject Priorities** — Assign Low / Medium / High / Critical priority per subject
- 🏫 **Multi-Institution** — Each registered school has isolated data
- 📱 **Fully Responsive** — Works on desktop, tablet, and mobile
- 🌙 **Dark / Light Mode** — Persistent theme toggle
- 🖨️ **Print / Export** — Browser print-to-PDF support for timetables
- ✏️ **Manual Edit** — Post-generation manual day/timeslot reassignment

---

## 📁 Project Structure

```
CODE/
├── app.py                          # Flask application entry point
├── requirements.txt
├── .env                            # Environment variables (not tracked)
├── src/
│   ├── routes/                     # Flask blueprints
│   │   ├── auth.py                 # Login / Register / Logout
│   │   ├── main.py                 # Dashboard & home
│   │   ├── management.py           # Teachers, Subjects, Timings
│   │   ├── generation.py           # Timetable generation wizard
│   │   └── timetable.py            # View & modify timetable
│   ├── services/
│   │   └── genetic_algorithm.py    # Core GA implementation
│   └── database/
│       └── database.py             # MySQL connection utilities
├── frontend/
│   ├── templates/                  # Jinja2 HTML templates (Tailwind CSS)
│   └── static/
│       └── style.css               # Print styles & scrollbar
├── demos/                          # Screenshot demos
└── 00 its sql SQL/
    ├── 01 schema.sql               # Database schema
    └── 02 run_queries.sql          # Sample seed data
```
