# Password Hashing & Authentication Demo

A secure Flask web application demonstrating best practices for user authentication, password hashing, and security notifications.

## Features

- **Secure User Registration**: Passwords are securely hashed using **bcrypt** (salted) before being stored in the database.
- **Authentication**: Secure login and logout functionality using Flask sessions.
- **Login Notifications**: Automated email alerts sent to the user upon every successful login to enhance security.
- **Dashboard**: Protected route accessible only to authenticated users.
- **Database Integration**: Persist user data using **MySQL**.

## Technology Stack

- **Backend**: Python, Flask
- **Database**: MySQL
- **Security**: Bcrypt (for password hashing)
- **Utilities**: dotenv (environment variables), smtplib (email sending)

## Prerequisites

- [Python 3.x](https://www.python.org/downloads/)
- [MySQL Server](https://dev.mysql.com/downloads/mysql/)

## Installation & Setup

1.  **Clone the repository**
    ```bash
    git clone <repository_url>
    cd <repository_folder>
    ```

2.  **Create a Virtual Environment**
    ```bash
    # Windows
    python -m venv venv
    venv\Scripts\activate

    # macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables**
    Create a `.env` file in the root directory (you can copy `.env.example` if available) and add your configurations:

    ```ini
    SECRET_KEY=your_secret_key
    
    # Database Configuration
    DB_USER=your_mysql_user
    DB_PASSWORD=your_mysql_password
    DB_HOST=localhost
    DB_NAME=your_database_name

    # Email Configuration (for Login Alerts)
    SMTP_SERVER=smtp.gmail.com
    SMTP_PORT=587
    SMTP_EMAIL=your_email@gmail.com
    SMTP_PASSWORD=your_email_app_password
    ```

5.  **Run the Application**
    ```bash
    python app.py
    ```
    The application will automatically initialize the database table if it doesn't exist.

6.  **Access the App**
    Open your browser and navigate to: `http://127.0.0.1:5000`

## Project Structure

- `app.py`: Main application logic, routes, and database handling.
- `templates/`: HTML templates for Login, Register, Dashboard, etc.
- `requirements.txt`: Python package dependencies.
- `.env`: Environment variables (do not commit this file).
