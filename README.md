# 🎓 Django Student Management System

💼 A robust Django-based Student Management System with 📊 full CRUD capabilities, 🗂️ interactive Bootstrap modal popups, 🔐 clean Django form validation, and 🗄️ SQLite database persistence.

---

## 📋 Table of Contents <details><summary>Click to expand/collapse</summary>

- [🌟 About the Project](#-about-the-project)
- [✨ Features](#-features)
- [🖥️ UI Views](#️-ui-views)
- [🏗️ Architecture](#️-architecture)
- [⚡ Tech Stack](#-tech-stack)
- [📁 Folder Structure](#-folder-structure)
- [🚀 Quick Start](#-quick-start)
- [🔌 URL Routing](#-url-routing)
- [🗄️ Database Models](#️-database-models)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

</details>

---

## 🌟 About the Project

This **Student Management System** is a responsive web application built using Python, Django, and Bootstrap. It allows educational institutions and administrators to maintain student records efficiently. Users can perform complete CRUD (Create, Read, Update, Delete) operations, search/view details in modals, and manage GPAs and fields of study through a beautiful, clean, and intuitive user interface.

```text
╔═══════════════════════════════════════════════════╗
║          🎓 Student Management System             ║
║                                                   ║
║     ┌────────────┐               ┌───────────┐    ║
║     │  Dashboard │──────────────►│ SQLite DB │    ║
║     └─────┬──────┘               └─────▲─────┘    ║
║           │                            │          ║
║           ▼                            │          ║
║   ┌───────────────┐                    │          ║
║   │  CRUD Actions │────────────────────┘          ║
║   │               │                               ║
║   │  ● Add        │                               ║
║   │  ● Edit       │                               ║
║   │  ● View Modal │                               ║
║   │  ● Delete     │                               ║
║   └───────────────┘                               ║
╚═══════════════════════════════════════════════════╝
```

---

## ✨ Features

### 🎫 Student CRUD Management
- **Add Students**: Register new students with field-of-study, email, and validation checks.
- **View Records**: Inspect specific records in details modal popups directly from the list view.
- **Edit Profiles**: Update existing student data with automatically populated edit forms.
- **Delete Records**: Safely remove student files via a confirmation warning modal.

### 📱 Responsive User Interface
- **Bootstrap 5**: A highly responsive layout that looks great on mobile, tablet, and desktop screens.
- **FontAwesome Integration**: Intuitive iconography representing actions, navigation links, and tags.
- **Modal Popups**: No-reload visual modals for student info views and delete confirmations.

### 🔐 Built-in Validations
- **Form Safety**: Utilizes Django's form validation pipeline (`StudentForm`).
- **Data Constraints**: Validates student number uniqueness, proper email formatting, and valid GPA floats.

---

## 🖥️ UI Views

### 🏠 All Students (Home Page)
The homepage displays all current student records in a responsive table, wrapping entries in an elegant card element. Actions are accessible via colored icon buttons.
```text
┌────────────────────────────────────────────────────────────────────────┐
│  🎓 Student Management System                  All Students  Add Student│
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   All Students                                                         │
│   ┌── Student Records ──────────────────────────────────────────────┐  │
│   │ Student No. | First Name | Last Name | Email | Field | GPA | Act│  │
│   │ ────────────────────────────────────────────────────────────────│  │
│   │ 1001        | John       | Smith    | j@s.com| CS    | 3.8 | 👁️✏️🗑️│  │
│   │ 1002        | Jane       | Doe      | j@d.com| Bio   | 3.9 | 👁️✏️🗑️│  │
│   └─────────────────────────────────────────────────────────────────┘  │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### 👁️ View Student Detail (Modal View)
Clicking the green info button (`👁️`) triggers an overlay dialog listing the selected student's full database details without loading a new page.
```text
┌───────────────────────────────────────────┐
│              Student Details              │
├───────────────────────────────────────────┤
│                                           │
│  ● Student Number: 1001                   │
│  ● First Name: John                       │
│  ● Last Name: Smith                       │
│  ● Email: john.smith@university.edu       │
│  ● Field of Study: Computer Science       │
│  ● GPA: 3.8                               │
│                                           │
├───────────────────────────────────────────┤
│                                 [ Close ] │
└───────────────────────────────────────────┘
```

### 📝 Add / Edit Student Page
Simple, card-based form layouts with full validation checks and feedback messaging.
```text
┌────────────────────────────────────────────────────────────────────────┐
│  🎓 Student Management System                  All Students  Add Student│
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│                            Add Student                                 │
│                    ┌── Student Registration ────────┐                  │
│                    │ Student Number: [____________] │                  │
│                    │ First Name:     [____________] │                  │
│                    │ Last Name:      [____________] │                  │
│                    │ Email:          [____________] │                  │
│                    │ Field of Study: [____________] │                  │
│                    │ GPA:            [____________] │                  │
│                    │                                │                  │
│                    │          [ Add ] [Cancel]      │                  │
│                    └────────────────────────────────┘                  │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph Client ["🖥️ Web Browser"]
        A[HTML / CSS / JS] -->|HTTP Requests| B[Django Router]
    end
    
    subgraph Backend ["⚙️ Django Backend Server"]
        B --> C[views.py Controller]
        C --> D[forms.py Validations]
        C --> E[models.py ORM]
    end
    
    subgraph Database ["🗄️ SQLite Database"]
        E <--> F[(db.sqlite3)]
    end
```

---

## ⚡ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Bootstrap 5 | Responsive structure and styling |
| **Frontend Icons** | FontAwesome 6 | Custom visual action indicators |
| **Backend Framework** | Django 5.x / 6.x | Routing, MVC Architecture, Form handling, CSRF protection |
| **Database** | SQLite 3 | Embedded filesystem SQL relational storage |
| **Environment** | Python 3.x | Base language execution runtime |

---

## 📁 Folder Structure

```text
📦 studentproject
├── 📄 __init__.py
├── 📄 asgi.py                          # ASGI web server configuration
├── 📄 settings.py                      # Project settings & database configuration
├── 📄 urls.py                          # Global url route controller
├── 📄 wsgi.py                          # WSGI web server configuration
├── 📂 students/                        # Django app for student management
│   ├── 📂 migrations/                  # Database migration registry
│   ├── 📂 static/                      # Static assets
│   │   ├── 📂 css/
│   │   │   └── 📄 bootstrap.min.css    # Core Bootstrap styling file
│   │   └── 📂 css1/                    # Empty folder
│   ├── 📂 templates/                   # HTML Template structure
│   │   └── 📂 students/                # Namespace folder for templates
│   │       ├── 📄 base.html            # Main site wrapper (navbar & layouts)
│   │       ├── 📄 index.html           # Main records dashboard page
│   │       ├── 📄 add.html             # Add new student form page
│   │       └── 📄 edit.html            # Edit existing student profile page
│   ├── 📄 admin.py                     # Admin site bindings
│   ├── 📄 apps.py                      # Django app metadata
│   ├── 📄 forms.py                     # Student Django form model & validations
│   ├── 📄 models.py                    # Student database scheme configuration
│   ├── 📄 tests.py                     # Unit test suites
│   ├── 📄 urls.py                      # Local application url routing
│   ├── 📄 views.py                     # Business views and controller actions
│   └── 📄 __init__.py
├── 📄 db.sqlite3                       # SQLite database file
├── 📄 manage.py                        # Django command-line executor
├── 📂 .venv/                           # Local Python virtual environment
└── 📄 README.md                        # Project documentation (You are here!)
```

---

## 🚀 Quick Start

### Prerequisites
Make sure you have the following installed on your machine:
- **Python** (version 3.10 or higher recommended)
- **Pip** (Python package installer)

---

### ⚡ Installation & Execution

Follow these steps to run the student management system locally:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/studentproject.git
   cd studentproject
   ```

2. **Set Up a Virtual Environment**
   ```bash
   python -m venv .venv
   ```

3. **Activate the Virtual Environment**
   - **Windows (PowerShell)**:
     ```powershell
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux**:
     ```bash
     source .venv/bin/activate
     ```

4. **Install Django**
   ```bash
   pip install django
   ```

5. **Run Migrations**
   ```bash
   python manage.py migrate
   ```

6. **Start the Development Server**
   ```bash
   python manage.py runserver
   ```

The application will start, and you can access it at **`http://127.0.0.1:8000/`**.

---

## 🔌 URL Routing

| View / Function | Endpoint | Method | Description |
| :--- | :--- | :--- | :--- |
| `views.index` | `/` | **GET** | Main landing page displaying all student records |
| `views.view_student` | `/<int:id>` | **GET** | Redirects to home page (Details are viewable in-modal) |
| `views.add` | `/add/` | **GET / POST** | Displays the student entry form / Submits new record |
| `views.edit` | `/edit/<int:id>/` | **GET / POST** | Displays the update form with populated data / Submits edits |
| `views.delete` | `/delete/<int:id>/` | **POST** | Removes a student record by ID |

---

## 🗄️ Database Models

### Student Model (`students/models.py`)

The application maps the following attributes using the Django ORM to SQLite:

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BigAutoField` | `primary_key=True` | Auto-incrementing identifier |
| `student_number` | `PositiveIntegerField` | - | Unique school record number |
| `first_name` | `CharField` | `max_length=50` | Student first name |
| `last_name` | `CharField` | `max_length=50` | Student last name |
| `email` | `EmailField` | `max_length=100` | E-mail address for notifications |
| `field_of_study` | `CharField` | `max_length=50` | Subject of majors / concentration |
| `gpa` | `FloatField` | - | Grade Point Average score |

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create.

1. **Fork** the project
2. **Create** your feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

⭐ **If you found this project helpful, please give it a star!** ⭐
