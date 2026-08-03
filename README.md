# Werkstudent Compliance Portal

An enterprise-grade HR compliance application built on the ServiceNow platform to manage, automate, and enforce "Werkstudent" (working student) labor laws in Germany.

This project was developed as a full-stack Proof of Concept (PoC) to demonstrate database architecture, server-side validation, background automation, and secure MVC frontend development within a massive enterprise ecosystem.

## Architecture & Tech Stack
* **Platform:** ServiceNow (Developer Instance)
* **Backend:** Relational Database, Server-Side JavaScript (ES5)
* **Frontend:** AngularJS, Bootstrap, HTML/CSS
* **Automation:** ServiceNow Flow Designer (Visual Cron/Worker Engine)
* **Integration:** GlideRecord API, ServiceNow REST API (Attachment handling)

## Key Features & Engineering Highlights

### 1. Relational Data Model & Server-Side Validation
Designed a custom database schema to track student enrollment data. Implemented a server-side JavaScript **Business Rule** to intercept database transactions before they commit, preventing managers from accidentally scheduling students for more than the legal 20-hour weekly limit during the academic semester.

### 2. Automated Background Workers (Cron)
Engineered a nightly scheduled worker using **Flow Designer** to query the database for Immatrikulationsbescheinigung (enrollment certificates) expiring within 14 days. The worker iterates through the resulting data array and dispatches personalized email webhooks to the affected students.

### 3. Row-Level Security (RBAC & ACLs)
Implemented strict **Access Control Lists (ACLs)** to enforce row-level security. While students are granted a "write" role to upload documents, the database dynamically evaluates their user ID against the record, ensuring users can only read and modify their own specific data payloads.

### 4. Custom MVC Self-Service Portal
Developed a custom Service Portal widget utilizing an MVC architecture:
* **Model (Server Script):** Securely queries the database for the logged-in user's profile and packages the data.
* **View (HTML/Bootstrap):** Renders a responsive, clean UI dashboard.
* **Controller (Client Script):** AngularJS controller that handles user input and securely POSTs file uploads (PDFs) to the backend attachment table via REST APIs.

## 📂 Installation & Usage
This repository contains the XML payload of the application configuration files. It is designed to be imported into a ServiceNow Personal Developer Instance (PDI) via the native **Source Control** integration. 

1. Fork or clone this repository.
2. Navigate to **Studio** in a ServiceNow instance.
3. Select **Import from Source Control** and provide the repository URL.
4. Once imported, the `Werkstudent Profile` table, backend logic, and Service Portal widgets will be active.
