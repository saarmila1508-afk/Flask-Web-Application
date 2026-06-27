# Flask-Web-Application
Developed a secure Flask-based web application using Python, HTML, CSS, Bootstrap, and SQLite. Implemented user authentication, registration, login, logout, and note management with CRUD functionality. Designed a responsive, user-friendly interface while ensuring secure data handling and seamless user experience
# Flask Notes Web Application

A secure and responsive web application developed using **Python**, **Flask**, **HTML**, **CSS**, **Bootstrap**, and **SQLite**. The application enables users to create an account, log in securely, and manage personal notes through an intuitive interface.

---

## Features

- User Registration
- Secure Login & Logout
- Authentication using Flask-Login
- Create Notes
- View Notes
- Delete Notes
- Responsive User Interface
- Flash Messages for User Feedback
- SQLite Database Integration

---

## Tech Stack

- Python
- Flask
- HTML5
- CSS3
- Bootstrap
- SQLite
- Jinja2

---

## Project Structure

```
FLASK WEB APP/
│
├── website/
│   ├── static/
│   │   └── css/
│   │       └── style.css
│   │
│   ├── templates/
│   │   ├── base.html
│   │   ├── home.html
│   │   ├── login.html
│   │   └── sign_up.html
│   │
│   ├── auth.py
│   ├── models.py
│   ├── views.py
│   ├── __init__.py
│   └── ...
│
├── main.py
├── requirements.txt
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone <repository-url>
```

### Navigate to the Project

```bash
cd FLASK-WEB-APP
```

### Create a Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python main.py
```

The application will start on:

```
http://127.0.0.1:5000/
```

---

## Screens

- Home Page
- Login Page
- Sign Up Page
- Notes Dashboard

---

## Database

- SQLite
- Stores user information securely
- Stores notes associated with authenticated users

---

## Future Enhancements

- Edit Notes
- Search Notes
- Dark Mode
- User Profile
- Password Reset
- Rich Text Notes
- File Attachments

---

## Learning Outcomes

This project helped in understanding:

- Flask Application Structure
- User Authentication
- Routing
- Templates with Jinja2
- Database Operations
- CRUD Functionality
- HTML & CSS Styling
- Bootstrap Components

---

## Author

**Thaslina D**

Computer Science and Engineering Student

Email: thaslina26@gmail.com

LinkedIn: *(Add your LinkedIn URL)*

GitHub: *(Add your GitHub URL)*

---

## License

This project is developed for educational and learning purposes.
