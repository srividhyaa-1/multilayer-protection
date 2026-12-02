# Multi-Layer Protection System

## Project Overview
Multi-Layer Protection is a Django-based secure data protection system designed to protect sensitive information using DES encryption, role-based access control, and admin-controlled key authorization.

The system provides multiple layers of security to help prevent unauthorized access to protected data.

## Technologies Used
- **Backend:** Python, Django
- **Frontend:** HTML, CSS
- **Security:** DES Encryption
- **Access Control:** Role-Based Access Control (RBAC)
- **Database:** Django-supported database (configured in the project)

## Key Features
- **DES Encryption:** Protects sensitive data through encryption.
- **Role-Based Access:** Controls user permissions based on assigned roles.
- **Admin-Controlled Key Authorization:** Provides administrator-controlled authorization for encryption key access.
- **Multi-Layer Security:** Combines encryption and access control for enhanced data protection.

## Project Structure
- `protectionproject/` – Main Django project configuration
- `security/` – Security application
- `main.py` – Project entry point
- `manage.py` – Django management utility
- `requirements.txt` – Python dependencies

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/srividhyaa-1/multilayer-protection.git
   ```

2. Navigate to the project directory:

   ```bash
   cd multilayer-protection
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run database migrations:

   ```bash
   python manage.py migrate
   ```

5. Start the development server:

   ```bash
   python manage.py runserver
   ```

6. Open your browser and visit:

   `http://127.0.0.1:8000/`

## Project Objective
To develop a secure web-based application that combines encryption, role-based permissions, and administrator-controlled authorization to improve data protection.

## Repository
[Multi-Layer Protection System](https://github.com/srividhyaa-1/multilayer-protection)
