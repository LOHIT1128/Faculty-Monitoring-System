A web-based solution for tracking and monitoring faculty tasks, attendance, and performance within educational institutions — replacing manual, error-prone processes with a centralized, automated platform.

---

## 📌 Project Overview

This project was developed as part of a **B.Tech in Information Technology** at **MVGR College of Engineering (A), Vizianagaram**, during the academic year 2024–25.

The Faculty Monitoring System (FMS) automates faculty data management, scheduling, and performance evaluation. It provides a centralized platform with role-based access for administrators, heads of departments, and faculty members — enabling real-time task tracking, login monitoring, and exportable reports.

---

## 👨‍💻 Team

| Name  |

| P. Sai Lohit |


---

## ✨ Features

- **Role-Based Access Control** — Separate dashboards and permissions for Master, HOD, and Faculty users
- **Task Management** — Add, view, update, and delete tasks with start/end timestamps and duration tracking
- **Employee Management** — Add employees individually or in bulk; view and update employee details
- **Login History & Reports** — Track all login activity with timestamps; export reports as PDF or CSV
- **Secure Authentication** — Session-based login with password reset via email token
- **Profile Management** — Each user can view and update their own profile details
- **Man-Hours Reporting** — Generate and export reports on total hours worked per faculty member

---

## 👥 User Types

| Role | Capabilities |
|------|-------------|
| Master | Full system access — manage employees, tasks, reports, login history |
| Head of Department (HOD) | Manage department faculty, assign tasks, view reports |
| Faculty | View and manage own tasks, view login history, update profile |

---

## 🗂️ Modules

The system is built around five core modules:

1. **Authentication & Authorization Module** — Secure login, session management, and password reset
2. **Task Module** — Create, track, and report on faculty tasks
3. **Employee Module** — Add and manage faculty/employee records
4. **Reports Module** — Generate and export reports (PDF/CSV/Print)
5. **Profile Module** — View and update personal information

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| Backend Language | PHP |
| Database | MySQL |
| Web Server | Apache (via XAMPP/WAMP) |
| Frontend | HTML, CSS, Bootstrap (AdminLTE) |
| Export | PDF / CSV / Print |

---

## 💻 Hardware Requirements

- OS: Windows 7+ / Android 7+ / macOS
- RAM: Minimum 4 GB
- Processor: Intel Celeron or above
- Storage: Minimum 64 GB

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/faculty-monitoring-system.git
cd faculty-monitoring-system
```

### 2. Set up a local server

Install [XAMPP](https://www.apachefriends.org/) or [WAMP](https://www.wampserver.com/) and start Apache and MySQL.

### 3. Import the database

- Open `phpMyAdmin` at `http://localhost/phpmyadmin`
- Create a new database (e.g., `fms_db`)
- Import the provided `.sql` file from the `/database` folder

### 4. Configure database connection

Open `database.php` and update the credentials:

```php
$conn = mysqli_connect("localhost", "root", "", "fms_db");
```

### 5. Run the application

Copy the project folder to your server's `htdocs` (XAMPP) or `www` (WAMP) directory, then visit:

```
http://localhost/faculty-monitoring-system/
```

---

## 📁 Project Structure

```
faculty-monitoring-system/
│
├── database.php              # Database connection
├── login.php                 # Login page and authentication
├── index.php                 # Dashboard (redirects based on role)
├── update_profile.php        # Profile update logic
├── logout.php                # Session destroy and logout
│
├── /tasks/                   # Task add, view, update, delete, reports
├── /employees/               # Employee add (single/bulk), view, update
├── /reports/                 # Login history, man-hour reports, export
├── /others/                  # Change password, login history
│
├── /assets/                  # CSS, JS, images
├── /database/                # SQL dump file
└── README.md
```

---

## 🗄️ Database Schema

The system uses five main tables:

| Table | Description |
|-------|-------------|
| `employee` | Stores faculty/employee records (id, name, email, department, designation, etc.) |
| `tasks` | Stores task details (task_id, emp_id, task name, type, start/end time, duration) |
| `log` | Records check-in and check-out timestamps per employee |
| `bin` | Soft-deleted tasks (trash/recycle bin) |
| `reset_pass` | Password reset tokens linked to employee email |

---

## 🖥️ Screenshots

| Screen | Description |
|--------|-------------|
| Login Page | Username/password authentication with session management |
| HOD/Master Dashboard | Shows currently logged-in users, total employees, tasks, and man-hours |
| Faculty Dashboard | Shows personal task count and total hours worked |

---

## 📊 System Flow

**Faculty flow:** Login → Dashboard → Tasks (Add/View/Update/Delete/Reports) → Others (Login History, Change Password) → Logout

**HOD/Master flow:** Login → Dashboard → Tasks + Employees (Add Single/Bulk, View, Update) + Others (Login History, Reports, Change Password) → Logout

---

## 🔮 Future Enhancements

- Mobile application development (Android/iOS)
- Integration with external HR or LMS systems
- Performance optimization for large-scale institutional deployment
- Automated email notifications for task deadlines
- AI-based workload analysis and scheduling suggestions

---

## 📄 License

This project was developed for academic purposes at MVGR College of Engineering (A), Vizianagaram, affiliated to JNTU Kakinada. Free to use for educational and non-commercial purposes.
