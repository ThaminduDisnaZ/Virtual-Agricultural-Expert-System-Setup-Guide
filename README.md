# EAgro - Virtual Agricultural Expert System
## Project Setup & Installation Guide

This guide provides step-by-step instructions to install, configure, and run the EAgro platform on a local development environment.

---

### 1. Prerequisites
Before running the project, ensure you have the following software installed on your machine:
*   **Node.js:** (Version 18 or higher) - [Download Here](https://nodejs.org/)
*   **MySQL Server:** You can use **XAMPP** or **MySQL Installer** - [Download XAMPP](https://www.apachefriends.org/index.html)
*   **Git Bash / Terminal:** (For running commands)

---

### 2. Database Setup
The system requires a MySQL database to function. We have provided a database export file (`.sql`).

1.  Open your MySQL management tool (e.g., **phpMyAdmin** via XAMPP, or **MySQL Workbench**).
2.  Create a new, empty database. Name it `eagro_db` (or any preferred name).
3.  Select the newly created database.
4.  Click on the **"Import"** tab.
5.  Choose the provided SQL file (e.g., `database/eagro_db.sql`) and click **"Go"** or **"Start Import"**.
6.  Ensure all tables (Users, Appointments, Feedbacks, etc.) have been created successfully.

---

### 3. Backend Setup (Node.js/Express)
The backend manages the API, Database connections, and Socket.io for the video calls.

1.  Open a terminal and navigate to the `backend` folder:
    ```bash
    cd backend
    ```
2.  Install the required dependencies:
    ```bash
    npm install
    ```
3.  Configure Environment Variables:
    *   Open the `.env` file in the `backend` folder.
    *   Update the database credentials to match your local MySQL server.
    ```env
    PORT=5000
    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=your_mysql_password_here  # Leave empty if no password
    DB_NAME=eagro_db
    JWT_SECRET=your_super_secret_jwt_key
    FRONTEND_URL=http://localhost:3000
    ```
4.  Start the backend server:
    ```bash
    npm run dev
    ```
    *You should see a message saying "Server running on port 5000" and "Connected to the database".*

---

### 4. Frontend Setup (Next.js/React)
The frontend contains the user interface for Farmers, Experts, and Admins.

1.  Open a **new** terminal window and navigate to the `frontend` folder:
    ```bash
    cd frontend
    ```
2.  Install the required dependencies:
    ```bash
    npm install
    ```
3.  Configure Environment Variables:
    *   Open the `.env.local` or `.env` file in the `frontend` folder.
    *   Ensure it points to your running backend server.
    ```env
    NEXT_PUBLIC_API_URL=http://localhost:5000/api
    NEXT_PUBLIC_SOCKET_URL=http://localhost:5000
    ```
4.  Start the frontend application:
    ```bash
    npm run dev
    ```
    *The frontend should compile and start running.*

---

### 5. Accessing the System
Once both servers are running successfully, you can access the application:

*   **Platform URL:** Open your browser and go to `http://localhost:3000`
*   You can now register a new account or log in with existing credentials provided in the database.

---
**Note on Video Calls:** The WebRTC video consultation requires camera and microphone permissions. Please "Allow" these permissions in your browser when prompted.
