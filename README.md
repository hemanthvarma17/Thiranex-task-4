# Blog Platform with Comments

A full-stack Blog Platform developed using **Flask**, **SQLite**, **HTML**, **CSS**, **Bootstrap**, and **JavaScript**. The platform allows users to create, edit, and manage blog posts while enabling readers to interact through comments. It provides secure authentication, content management, and database integration.

## 📌 Project Overview

The Blog Platform is designed to provide a space where users can publish articles, share knowledge, and engage with readers through comments. Registered users can create and manage blog posts, while visitors can browse content and participate in discussions.

This project was developed as part of the **Thiranex Internship Program** to demonstrate full-stack web development, RESTful API implementation, database management, and user authentication.

---

## 🚀 Features

### 🔐 User Authentication

- User Registration
- User Login
- Logout Functionality
- Secure Password Hashing using bcrypt
- Session Management

### 📝 Blog Management

- Create Blog Posts
- Edit Blog Posts
- Delete Blog Posts
- View All Blog Posts
- Filter Posts by Category

### 💬 Comment System

- Add Comments to Posts
- View Comments
- User Interaction and Discussions

### 📂 Categories and Tags

- Technology
- Programming
- Cybersecurity
- Machine Learning
- Web Development

### 🔍 Search Functionality

- Search Blogs by Title
- Search Blogs by Keywords
- Filter by Category

### 📊 User Dashboard

- View Published Posts
- View Total Comments
- Manage Blog Content

### 📱 Responsive Design

- Mobile Friendly
- Tablet Friendly
- Desktop Friendly

---

## 💻 Technologies Used

### Frontend

- HTML5
- CSS3
- Bootstrap 5
- JavaScript

### Backend

- Python
- Flask

### Database

- SQLite

### Security

- Flask-Bcrypt
- Session Management

### Development Tools

- VS Code
- Git
- GitHub

---

## 📂 Project Structure

```text
blog-platform/
│
├── app.py
├── blog.db
├── requirements.txt
│
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── home.html
│   ├── create_post.html
│   ├── edit_post.html
│   ├── post_details.html
│   ├── dashboard.html
│   └── profile.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── uploads/
│
└── README.md
```

---

## 🗄 Database Schema

### Users Table

```sql
CREATE TABLE users(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL
);
```

### Posts Table

```sql
CREATE TABLE posts(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    category TEXT,
    image TEXT,
    created_at DATETIME,
    user_id INTEGER,
    FOREIGN KEY(user_id) REFERENCES users(id)
);
```

### Comments Table

```sql
CREATE TABLE comments(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    comment TEXT NOT NULL,
    created_at DATETIME,
    user_id INTEGER,
    post_id INTEGER,
    FOREIGN KEY(user_id) REFERENCES users(id),
    FOREIGN KEY(post_id) REFERENCES posts(id)
);
```

---

## ⚙️ Installation Guide

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/blog-platform.git
cd blog-platform
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install flask flask-bcrypt
```

### Step 5: Run the Application

```bash
python app.py
```

### Step 6: Open Browser

```text
http://127.0.0.1:5000
```

---

## 📝 Application Workflow

### User Registration

Users create an account using:

- Username
- Email
- Password

Passwords are securely hashed before storage.

### User Login

Registered users can log in securely and access their dashboard.

### Create Blog Post

Users can:

- Write blog content
- Select categories
- Upload images
- Publish posts

### Manage Posts

Users can:

- Edit existing posts
- Delete posts
- View all published blogs

### Comment on Posts

Readers can:

- Leave comments
- Participate in discussions
- Engage with blog authors

---

## 🔒 Security Features

### Password Hashing

Passwords are encrypted using bcrypt before storage.

```python
bcrypt.generate_password_hash(password)
```

### SQL Injection Prevention

Parameterized SQL queries are used.

```python
cursor.execute(
    "SELECT * FROM users WHERE email=?",
    (email,)
)
```

### Session Management

Authenticated user sessions are managed securely using Flask sessions.

```python
session['user_id']
```

---

## 🌐 REST API Endpoints

### Authentication APIs

```http
POST /register
POST /login
GET /logout
```

### Blog APIs

```http
GET /posts
POST /posts
PUT /posts/<id>
DELETE /posts/<id>
```

### Comment APIs

```http
POST /comments
GET /comments/<post_id>
```

---

## 📸 Screenshots

### Registration Page

- User account creation form

### Login Page

- Secure authentication page

### Home Page

- List of published blog posts

### Create Blog Page

- Blog editor form

### Blog Details Page

- Full blog content
- Comments section

### Dashboard

- User posts management

---

## 🎯 Learning Outcomes

This project demonstrates:

- Full Stack Web Development
- Flask Framework
- Database Integration
- Authentication Systems
- CRUD Operations
- RESTful API Development
- Session Handling
- Content Management Systems
- Responsive Web Design
- Secure Coding Practices

---

## 🔮 Future Enhancements

- Rich Text Editor (CKEditor/TinyMCE)
- Blog Likes and Reactions
- User Profiles
- Follow Authors Feature
- Blog Analytics Dashboard
- Email Notifications
- Dark Mode
- Social Media Sharing

---

## 📈 Expected Outcome

A fully functional blogging platform where users can publish articles, interact through comments, manage content, and gain hands-on experience with modern full-stack web development practices.

---

## 👨‍🎓 Internship Information

**Internship Program:** Thiranex Internship Program

**Domain:** Full Stack Web Development

**Project:** Blog Platform with Comments

---

## 👤 Author

**Dharani Prathipati**

Computer Science Engineering Student

GitHub: https://github.com/DharaniP-27

LinkedIn: Add Your LinkedIn Profile Link

---

## 📄 License

This project is developed for educational and internship purposes. Free to use and modify for learning and academic projects.# Thiranex-task-4
