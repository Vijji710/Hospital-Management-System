# 🏥 Hospital Management System

## 📌 Project Description

The Hospital Management System is a web-based application developed using Python and Django. It helps manage hospital-related information through a simple and user-friendly interface.

## 🚀 Features

- Hospital management
- User-friendly interface
- Django-based web application
- Database integration
- Organized application structure

## 🛠️ Technologies Used

- Python
- Django
- HTML
- CSS
- SQLite
- Bootstrap (if used)

## 📂 Project Structure

```text
hospital_management/
│
├── hospital/
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
│
├── hospital_management/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Vijji710/Hospital-Management-System.git
```

### 2. Navigate to the project folder

```bash
cd Hospital-Management-System
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Run database migrations

```bash
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## 👩‍💻 Developer

Developed as a Django-based Hospital Management System project.

## 📄 License

This project is created for educational purposes.