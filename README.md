# Expense Flow 💰

Expense Flow is a personal finance management web application built using Python and Django. It helps users manage their income and expenses, track transactions and view their financial activity through a dashboard.

## ✨ Features

- User login and authentication
- Personal dashboard
- Income tracking
- Expense tracking
- Add new transactions
- Edit existing transactions
- Delete transactions
- User-specific transaction records
- SQLite database integration

## 🛠️ Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite (development)
- **Frontend:** HTML, CSS
- **Framework:** Django

## 🚀 Installation

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Create an administrator account (optional)

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open your browser:

`http://127.0.0.1:8000`

## 🗄️ Database

The development version uses SQLite (`db.sqlite3`) to store transaction data.

For production deployment, configure a persistent database rather than relying on temporary deployment storage.

## 🎯 Project Purpose

Expense Flow was developed to practice Django web development, user authentication, database operations and CRUD functionality while building a practical personal finance management application.

## 👨‍💻 Developer

Developed as a personal project.
[![Architecture diagram of vikasvikky54438-ui/expense-tracker](https://gitdiagram.com/vikasvikky54438-ui/expense-tracker/diagram.png)](https://gitdiagram.com/vikasvikky54438-ui/expense-tracker?utm_source=readme&utm_medium=picture)
