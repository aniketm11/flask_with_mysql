Absolutely. Below is a **complete `README.md`** you can use for your GitHub repository. It documents the project, AWS EC2 deployment, MariaDB setup, Flask environment, database schema, authentication, admin portal, Security Group, testing, and your final screenshots.

I have **not included your actual `.env` password or database secrets** in the README. The README uses placeholders for security.

# 🚀 Flask + MySQL Cloud Deployment on AWS EC2

A complete **Flask + MySQL/MariaDB web application deployment** performed on an **AWS EC2 instance**.

This project was completed as a Cloud Computing & DevOps practical exercise covering:

* MySQL/MariaDB database initialization
* Flask application configuration
* Python virtual environment
* Environment variables using `.env`
* Secure password hashing
* User registration and login
* Session-based authentication
* Protected user dashboard
* Password reset
* Administrator authentication
* Administrator dashboard and user metrics
* AWS EC2 deployment
* AWS Security Group configuration
* Public IP access on port `5000`

---

## 📌 Project Overview

The application is a lightweight Flask web application connected to a MySQL-compatible MariaDB database.

The application allows users to:

1. Register an account
2. Log in securely
3. Access a protected dashboard
4. View their account information
5. Reset their password

Administrators can:

1. Log in through a dedicated admin login page
2. Access an administrator dashboard
3. View total student users
4. View total administrator accounts
5. View total database accounts
6. View all registered users
7. View username, email, role, and registration date

The application was deployed on an AWS EC2 instance and made publicly accessible through port `5000`.

---

# 🏗️ Architecture

```text
                    Internet
                       |
                       |
                AWS EC2 Public IP
                       |
                       | TCP :5000
                       |
              +-------------------+
              |    Flask App      |
              |    app.py         |
              +-------------------+
                       |
                       | PyMySQL
                       |
              +-------------------+
              | MariaDB / MySQL   |
              |                   |
              | cloud_test_db     |
              |      users        |
              +-------------------+
```

---

# 📂 Project Structure

```text
flask_with_mysql/
│
├── app.py
├── config.py
├── schema.sql
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── screenshots/
│   ├── 01_mysql_users.png
│   ├── 02_student_dashboard.png
│   ├── 03_admin_dashboard.png
│   └── 04_live_ec2_application.png
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── reset_password.html
│   ├── dashboard.html
│   ├── admin_login.html
│   └── admin_dashboard.html
│
└── static/
    └── css/
        └── style.css
```

---

# ☁️ AWS EC2 Deployment

## 1. Launch EC2 Instance

An EC2 instance was created for hosting the Flask application.

Example configuration:

```text
Cloud Provider: AWS
Service: EC2
Instance Type: t3.micro
Region: us-east-1
Operating System: Amazon Linux
```

The instance was named:

```text
flask-task
```

After launching the instance, the instance was accessed using **EC2 Instance Connect**.

---

# 🔐 AWS Security Group Configuration

The Flask application runs on port `5000`.

An inbound Security Group rule was configured:

```text
Type: Custom TCP
Port: 5000
Source: My IP
```

For testing from a specific machine, allowing only the current public IP is recommended.

The application can then be accessed using:

```text
http://<EC2-PUBLIC-IP>:5000
```

Example:

```text
http://3.94.205.0:5000
```

> Note: The EC2 public IP can change if the instance is stopped and started unless an Elastic IP is assigned.

---

# 🗄️ MariaDB / MySQL Setup

## 2. Install MariaDB

On the EC2 server:

```bash
sudo dnf update -y
sudo dnf install mariadb105-server -y
```

Start MariaDB:

```bash
sudo systemctl start mariadb
```

Enable MariaDB at boot:

```bash
sudo systemctl enable mariadb
```

Check the service:

```bash
sudo systemctl status mariadb
```

---

# 🔑 MariaDB Root Login

Connect to MariaDB:

```bash
sudo mariadb
```

A root password was configured for the database server.

For security, the real password is **not stored in this README**.

---

# 🗃️ Database Initialization

The application uses:

```text
cloud_test_db
```

Create the database:

```sql
CREATE DATABASE IF NOT EXISTS `cloud_test_db`
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Select the database:

```sql
USE cloud_test_db;
```

---

# 👤 Users Table

Create the `users` table:

```sql
CREATE TABLE IF NOT EXISTS `users` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `username` VARCHAR(50) NOT NULL UNIQUE,
    `email` VARCHAR(100) NOT NULL UNIQUE,
    `password_hash` VARCHAR(255) NOT NULL,
    `role` ENUM('user', 'admin') DEFAULT 'user',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

The table contains:

```text
id
username
email
password_hash
role
created_at
```

---

# 👑 Default Administrator

The application contains a seeded administrator account.

```text
Username: admin
Email: admin@cloudtest.com
Role: admin
```

The administrator password is stored as a **secure password hash**, not plaintext.

The application uses Werkzeug password hashing for authentication.

---

# 🔍 Verify Database

Connect to MariaDB:

```bash
mysql -u root -p
```

Then:

```sql
USE cloud_test_db;
```

Check tables:

```sql
SHOW TABLES;
```

Expected:

```text
users
```

Check registered users:

```sql
SELECT * FROM users;
```

The completed deployment contains:

```text
admin
aniket
student1
```

The two student accounts have the role:

```text
user
```

and the administrator has:

```text
admin
```

---

# 🐍 Flask Application Setup

## 3. Clone the Repository

On the EC2 instance:

```bash
git clone https://github.com/Sushant123456789/flask_with_mysql.git
```

Enter the project directory:

```bash
cd flask_with_mysql
```

---

# 🧪 Python Virtual Environment

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

After activation, the terminal should show:

```text
(venv)
```

---

# 📦 Install Python Dependencies

Install all dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

The application uses Python packages required for:

* Flask
* PyMySQL
* python-dotenv
* Werkzeug
* Flask application functionality

---

# ⚙️ Environment Configuration

Create the `.env` file from the example:

```bash
cp .env.example .env
```

Open the environment file:

```bash
nano .env
```

Example configuration:

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=YOUR_DATABASE_PASSWORD
MYSQL_DB=cloud_test_db

SECRET_KEY=YOUR_SECRET_KEY

PORT=5000
```

Replace:

```text
YOUR_DATABASE_PASSWORD
```

and:

```text
YOUR_SECRET_KEY
```

with the actual values on the EC2 server.

### Security

The real `.env` file must **never be uploaded to GitHub**.

The repository should contain:

```text
.env.example
```

but not:

```text
.env
```

The `.gitignore` file should include:

```gitignore
.env
venv/
__pycache__/
*.pyc
```

---

# 🔗 Flask + MySQL Connection

The Flask application reads the database configuration from environment variables.

Example configuration:

```python
MYSQL_HOST = os.getenv("MYSQL_HOST")
MYSQL_PORT = int(os.getenv("MYSQL_PORT", 3306))
MYSQL_USER = os.getenv("MYSQL_USER")
MYSQL_PASSWORD = os.getenv("MYSQL_PASSWORD")
MYSQL_DB = os.getenv("MYSQL_DB")
```

The application uses **PyMySQL** to communicate with MariaDB/MySQL.

This prevents database credentials from being hardcoded directly into the Flask source code.

---

# ▶️ Run Flask Application

Activate the virtual environment:

```bash
source venv/bin/activate
```

Start the application:

```bash
python app.py
```

The application runs on:

```text
0.0.0.0:5000
```

Expected output:

```text
Serving Flask app
Debug mode: on
Running on all addresses (0.0.0.0)
Running on http://127.0.0.1:5000
Running on http://<PRIVATE-IP>:5000
```

The important requirement is:

```text
0.0.0.0:5000
```

---

# 🌐 Access Application

After configuring the AWS Security Group, access the application using the EC2 public IP:

```text
http://<EC2-PUBLIC-IP>:5000
```

Example:

```text
http://3.94.205.0:5000
```

---

# 👨‍🎓 User Features

## User Registration

Users can register through:

```text
/register
```

Registration stores:

```text
username
email
password_hash
role
created_at
```

Passwords are securely hashed using Werkzeug before being stored in the database.

---

# 🔐 User Login

Users can log in through:

```text
/login
```

Successful authentication creates a session.

Example flow:

```text
User
  |
  v
Login
  |
  v
Verify username/email
  |
  v
Verify password hash
  |
  v
Create session
  |
  v
Dashboard
```

---

# 📊 Protected User Dashboard

Authenticated users can access:

```text
/dashboard
```

The dashboard displays account information such as:

```text
User ID
Username
Email
Account Role
Registration Date
```

Unauthenticated users cannot directly access the protected dashboard.

---

# 🔄 Password Reset

Users can reset their password using the application's password reset functionality.

The password reset process updates the stored password hash rather than storing a plaintext password.

---

# 👑 Administrator Portal

## Admin Login

The administrator has a dedicated login page:

```text
/admin/login
```

The application verifies:

```text
username/email
password
role = admin
```

Only an account with:

```text
role = admin
```

can access the administrator dashboard.

---

# 📈 Administrator Dashboard

Admin dashboard:

```text
/admin/dashboard
```

The dashboard displays live database metrics.

Example completed deployment:

```text
Total Student Users: 2
Admin Accounts: 1
Total DB Accounts: 3
```

It also displays a registered user directory containing:

```text
ID
Username
Email
Role
Created At
```

Completed records include:

```text
student1
aniket
admin
```

---

# 🧪 Testing Performed

## Test 1 — Database

```sql
USE cloud_test_db;
SELECT * FROM users;
```

Result:

```text
admin
aniket
student1
```

Status:

```text
PASS
```

---

## Test 2 — Student Registration

A student account was registered successfully.

Status:

```text
PASS
```

---

## Test 3 — Student Login

A registered student successfully logged in.

Status:

```text
PASS
```

---

## Test 4 — Protected Dashboard

The authenticated student accessed:

```text
/dashboard
```

The dashboard displayed the student's account details.

Status:

```text
PASS
```

---

## Test 5 — Admin Authentication

The administrator successfully authenticated through:

```text
/admin/login
```

Status:

```text
PASS
```

---

## Test 6 — Admin Authorization

The administrator accessed:

```text
/admin/dashboard
```

The dashboard displayed:

```text
Total Student Users: 2
Admin Accounts: 1
Total DB Accounts: 3
```

Status:

```text
PASS
```

---

## Test 7 — Public EC2 Access

The Flask application was accessed using:

```text
http://3.94.205.0:5000
```

Status:

```text
PASS
```

---

# 📸 Deployment Evidence

## 1. MySQL Database

![MySQL Database](screenshots/01_mysql_users.png)

The screenshot demonstrates the MariaDB database and registered users.

---

## 2. Student Dashboard

![Student Dashboard](screenshots/02_student_dashboard.png)

The screenshot demonstrates authenticated student access and account information.

---

## 3. Administrator Dashboard

![Admin Dashboard](screenshots/03_admin_dashboard.png)

The screenshot demonstrates:

* Administrator authentication
* Student count
* Administrator count
* Total database accounts
* Registered user directory
* User roles
* Registration dates

---

## 4. Live AWS EC2 Application

![AWS EC2 Application](screenshots/04_live_ec2_application.png)

The screenshot demonstrates the Flask application running on the AWS EC2 public IP.

---

# 📋 Practical Exam Requirements

The completed project covers the following five areas:

| Task   | Requirement                                    | Status      |
| ------ | ---------------------------------------------- | ----------- |
| Task 1 | MySQL/MariaDB database initialization          | ✅ Completed |
| Task 2 | Flask environment and `.env` configuration     | ✅ Completed |
| Task 3 | Registration, login, dashboard, password reset | ✅ Completed |
| Task 4 | Admin login, metrics and user directory        | ✅ Completed |
| Task 5 | AWS EC2 deployment and port 5000 access        | ✅ Completed |

---

# 🏆 Final Demonstration

For practical demonstration:

### Live Application

```text
http://<EC2-PUBLIC-IP>:5000
```

### Admin Login

```text
URL:
http://<EC2-PUBLIC-IP>:5000/admin/login

Username:
admin

Password:
Use the configured lab administrator password.
```

Do not publish the administrator password in this README.

### MySQL Demonstration

```bash
mysql -u root -p
```

Then:

```sql
USE cloud_test_db;

SELECT * FROM users;
```

The database should show at least two student users.

---

# 🛡️ Security Practices

This project follows several basic security practices:

* Passwords are stored using password hashing.
* Database credentials are stored in `.env`.
* `.env` is excluded from Git.
* Secret keys are not hardcoded in the repository.
* Admin access checks the user's role.
* User dashboards require authentication.
* Database credentials are not exposed in application URLs.
* AWS Security Group controls access to port `5000`.

---

# ⚠️ Production Deployment Note

The Flask development server is suitable for a practical demonstration and testing environment.

For production deployment, use a production WSGI server such as:

```text
Gunicorn
```

and place it behind a reverse proxy such as:

```text
Nginx
```

HTTPS should also be configured for production applications.

---

# 🧹 Useful Commands

## Check Flask process

```bash
ps aux | grep python
```

## Check port 5000

```bash
sudo ss -tulpn | grep 5000
```

## Check MariaDB

```bash
sudo systemctl status mariadb
```

## Start MariaDB

```bash
sudo systemctl start mariadb
```

## Enable MariaDB

```bash
sudo systemctl enable mariadb
```

## Activate virtual environment

```bash
source venv/bin/activate
```

## Start Flask

```bash
python app.py
```

## Stop Flask

```text
Ctrl + C
```

---

# 🔧 GitHub Upload

After adding the deployment screenshots:

```bash
git status
```

Add the screenshots:

```bash
git add screenshots/
```

Commit:

```bash
git commit -m "Add AWS EC2 deployment evidence"
```

Push:

```bash
git push origin main
```

Verify:

```bash
git status
```

The repository should contain both the application source code and deployment evidence.

---

# 📚 Technologies Used

```text
Python
Flask
PyMySQL
MariaDB / MySQL
HTML
CSS
Jinja2
Werkzeug
python-dotenv
Git
GitHub
AWS EC2
AWS Security Groups
Linux
```

---

# 👨‍💻 Project Result

The Flask + MySQL application was successfully deployed to an AWS EC2 instance.

The completed deployment demonstrates:

```text
Flask Application
        ↓
Python Virtual Environment
        ↓
PyMySQL
        ↓
MariaDB Database
        ↓
User Authentication
        ↓
Protected Dashboard
        ↓
Administrator Portal
        ↓
AWS EC2 Public IP
        ↓
Port 5000
```

**Project Status: ✅ Completed**

**Deployment Status: ✅ Working**

**Database Status: ✅ Connected**

**User Authentication: ✅ Working**

**Admin Portal: ✅ Working**

**AWS EC2 Access: ✅ Working**

