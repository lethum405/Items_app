# 🌧️ RainTrack

**RainTrack** is a web-based rainfall monitoring application developed using **Python, Flask, SQLite, Bootstrap, and Chart.js**.

The application allows users to record rainfall information, store it in a database, and visualize rainfall data through an interactive web interface.

This project was developed as part of my ongoing learning in **web development, databases, Python programming, and data visualization**.

---

## 📌 Project Overview

RainTrack was created to provide a simple way of capturing and monitoring rainfall information.

The application combines a **Flask backend**, **SQLite database**, and **interactive charts** to provide users with a central place to manage and view rainfall records.

### Main technologies

* 🐍 Python
* 🌐 Flask
* 🗄️ SQLite
* 🎨 HTML / CSS
* 🅱️ Bootstrap
* 📊 Chart.js
* 📦 Python dependencies managed with `requirements.txt`

---

## ✨ Features

* Add rainfall records
* Store rainfall data using SQLite
* View recorded rainfall information
* Visualize rainfall data using charts
* Web-based user interface
* Responsive Bootstrap layout
* Flask-based backend
* Input handling and validation
* Database integration

---

## 🏗️ Project Structure

```text
RainTrack/
│
├── items_app/
│   ├── ...
│   └── ...
│
├── requirements.txt
├── README.md
└── ...
```

> The exact structure may change as the project continues to be developed.

---

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/RainTrack.git
```

### 2. Open the project directory

```bash
cd RainTrack
```

### 3. Create a virtual environment

It is recommended to use a virtual environment for the project.

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 5. Install the required dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

Depending on how the Flask application is structured, run the appropriate application file, for example:

```bash
python items_app/app.py
```

The application should then be available at:

```text
http://127.0.0.1:5000
```

---

## 📊 Data Visualization

RainTrack uses **Chart.js** to present rainfall information visually.

The purpose of the charts is to make rainfall patterns easier to understand than viewing raw database records alone.

---

## 🗄️ Database

RainTrack uses **SQLite** for data storage.

The database is used to store rainfal
