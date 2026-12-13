# 🌍 FieldSync – Workforce Attendance Management System

\<p align="center">   \<strong>A GPS-Based Employee Attendance & Workforce Management Platform\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Project-FieldSync-blue?style=for-the-badge](https://img.shields.io/badge/Project-FieldSync-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Status-Development-orange?style=for-the-badge](https://img.shields.io/badge/Status-Development-orange?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Platform-Web%20Application-success?style=for-the-badge](https://img.shields.io/badge/Platform-Web%20Application-success?style=for-the-badge)" /> \</p>

---

## 📌 About the Project

**FieldSync** is a web-based workforce attendance management system designed to simplify employee attendance tracking across multiple geographical locations.

It combines GPS location capture, live camera photo verification, automated timestamps, and centralized attendance management.

The platform helps organizations monitor field employees, maintain monthly attendance records, and provide HR teams with a centralized dashboard.

## ✨ Key Features

| Feature                     | Description                                             |
| --------------------------- | ------------------------------------------------------- |
| 🔐 Employee Login           | Secure employee authentication                          |
| 📍 GPS Tracking             | Captures the employee's current geographical location   |
| 📸 Live Camera              | Captures attendance photos through the camera           |
| 🕒 Automatic Timestamp      | Records date and time automatically                     |
| 🗺️ Location Identification | Identifies location, district and state where available |
| 📊 HR Dashboard             | Displays employee attendance records                    |
| 📅 Monthly Records          | Organizes attendance month-wise                         |
| 👥 User Management          | Admin can manage employee and HR accounts               |
| ☁️ Cloud Storage            | Stores attendance data and photos in Google services    |

## 🛠️ Technology Stack

\<p align="center">
&#x20; \<img src="[https://skillicons.dev/icons?i=html,css,js,git,github](https://skillicons.dev/icons?i=html,css,js,git,github)" />
\</p>

| Technology         | Purpose                    |
| ------------------ | -------------------------- |
| HTML5              | Webpage structure          |
| CSS3               | User interface and styling |
| JavaScript         | Frontend functionality     |
| Google Apps Script | Backend processing         |
| Google Sheets      | Attendance database        |
| Google Drive       | Photo storage              |
| Geolocation API    | GPS location capture       |
| GitHub             | Source code management     |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Employee / HR / Admin] --> B[FieldSync Web Application]
    B --> C[Google Apps Script Backend]
    C --> D[Authentication]
    C --> E[GPS and Location Processing]
    C --> F[Attendance Processing]
    F --> G[Google Sheets]
    E --> H[Location Information]
    F --> I[Google Drive Photo Storage]
    G --> J[HR Dashboard]
    I --> J
    J --> K[Attendance Monitoring]
```

## 🔄 Employee Attendance Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Open FieldSync Website]
    B --> C[Employee Login]
    C --> D{Credentials Valid?}
    D -- No --> E[Show Login Error]
    E --> C
    D -- Yes --> F[Open Attendance Page]
    F --> G[Allow Camera and GPS]
    G --> H[Capture Current Location]
    H --> I[Open Live Camera]
    I --> J[Take Attendance Photo]
    J --> K[Add Remark]
    K --> L[Submit Attendance]
    L --> M[Validate Attendance]
    M --> N[Save Record in Google Sheets]
    M --> O[Save Photo in Google Drive]
    N --> P[Attendance Confirmation]
    O --> P
    P --> Q([End])
```

## 👨‍💼 HR & Admin Workflow

```mermaid
flowchart TD
    A([Start]) --> B[HR / Admin Login]
    B --> C[Open Dashboard]
    C --> D[View Attendance Records]
    D --> E[Filter by Date]
    D --> F[Filter by State]
    D --> G[View Employee Records]
    G --> H[View Attendance Photo]
    C --> I[Manage Employee Accounts]
    C --> J[Manage HR Accounts]
    C --> K[Monitor Monthly Attendance]
    H --> L([End])
    I --> L
    J --> L
    K --> L
```

## 🗄️ Database Structure

### Employees Sheet

| Field         | Description                   |
| ------------- | ----------------------------- |
| Employee ID   | Unique employee identifier    |
| Employee Name | Full name                     |
| Username      | Login username                |
| Password Hash | Securely stored password hash |
| Role          | Employee / HR / Admin         |
| Status        | Active / Inactive             |

### Attendance Sheet

| Field         | Description                |
| ------------- | -------------------------- |
| Employee ID   | Employee identification    |
| Employee Name | Employee name              |
| Date          | Attendance date            |
| Time          | Attendance timestamp       |
| Latitude      | GPS latitude               |
| Longitude     | GPS longitude              |
| Location      | Captured location details  |
| State         | Identified state           |
| District      | Identified district        |
| Photo         | Attendance photo reference |
| Remark        | Employee remark            |

*Actual sheet columns should match the deployed application configuration.*

## 📂 Project Structure

```text
FieldSync/
│
├── Code.gs
│
├── Index.html
│
└── README.md
```

| File       | Responsibility                                              |
| ---------- | ----------------------------------------------------------- |
| Code.gs    | Backend, authentication, attendance and database operations |
| Index.html | Frontend, employee interface and HR dashboard               |
| README.md  | Project documentation                                       |

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/FieldSync.git
```

### 2. Open Google Apps Script

Visit:

[https://script.google.com/](https://script.google.com/)

### 3. Create a New Project

Create a Google Apps Script project and add:

- `Code.gs`
- `Index.html`

### 4. Configure Google Services

Set up the required Google Spreadsheet and Google Drive folder IDs in the script.

### 5. Initialize the System

Run the setup function and complete the required authorization.

### 6. Deploy the Web Application

1. Click Deploy.
2. Select New deployment.
3. Choose Web app.
4. Configure execution and access permissions according to your organization's policy.
5. Deploy and test the application.

## 🔐 Security & Privacy

- Passwords should never be stored in plain text.
- Employee records must remain private.
- Google Drive photo access should be restricted to authorized users.
- Spreadsheet and Drive identifiers should not be exposed publicly.
- Admin and HR permissions should be controlled.
- GPS and camera permissions should be requested transparently.

**Important:** Browser GPS and camera capture provide useful attendance evidence, but do not independently guarantee the employee's physical presence or prevent location spoofing.

## 🚀 Future Enhancements

| Enhancement             | Objective                             |
| ----------------------- | ------------------------------------- |
| Attendance Reports      | Generate PDF and Excel reports        |
| Advanced Analytics      | Employee attendance insights          |
| Geofencing              | Define permitted attendance locations |
| Leave Management        | Manage employee leave requests        |
| Payroll Integration     | Connect attendance with payroll       |
| Notifications           | Attendance alerts and reminders       |
| Multi-Branch Management | Manage multiple work locations        |

## 🎯 Project Objective

To develop a cost-effective, scalable and easy-to-use digital attendance management solution for organizations managing distributed field workforces.

---

\<p align="center">
&#x20; \<strong>FieldSync\</strong>
&#x20; \<br/>
&#x20; Smart Workforce. Smarter Attendance.
&#x20; \<br/>\<br/>
&#x20; Built with HTML, JavaScript and Google Apps Script.
\</p>

