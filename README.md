# 🎫 Incident Management System

A full-stack web application for managing IT support incidents within an organization (e.g., an educational institution). Built as a final project for Web Application Development (DAW), following SCRUM methodology with Taiga.

## 📋 Overview

The system allows staff members to report IT incidents, which are then triaged, assigned to technicians, tracked through multiple actions, and resolved. It also includes a MongoDB-based access logging and analytics module.

## ✨ Features

### 👤 User
- Submit new incidents (department, date, description)
- Check the status and progress of an incident
- View visible technician updates

### 🛠️ IT Manager
- Review and assign incidents to technicians
- Classify incidents by type and set priority (High / Medium / Low)

### 👨‍💻 Technician
- Register actions taken on incidents (description, time spent, visibility)
- Mark incidents as resolved
- View workload reports grouped by priority (3-table SQL JOIN with aggregation)

### 📊 Admin
- Department consumption reports (incidents and time spent per department, using SQL subqueries)
- Access statistics dashboard (MongoDB aggregation pipelines): total visits, most visited pages, most active users, usage trends over time, with filters by date/user/page

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP (procedural) |
| Relational DB | MySQL |
| Logging / Analytics | MongoDB |
| Frontend | HTML, CSS, Bootstrap, JavaScript, Chart.js |
| Containerization | Docker / Docker Compose |
| DB Admin Tools | Adminer, Mongo Express |
| Version Control | Git / GitHub (feature branches + pull requests) |

## 🏗️ Architecture

- Classic procedural PHP, each `.php` file acts as an independent endpoint (no framework, no router)
- Direct database access via PDO/MySQLi with prepared statements (SQL injection protection)
- Session-based access control by role
- MongoDB used exclusively for access logging, with aggregation pipelines for the admin analytics panel (documented in `db_init/docs/mongodb-pipelines.md`)
- Fully containerized development environment (`docker compose up -d`)

## 🚀 Getting Started

### Prerequisites
- Docker and Docker Compose installed

### Run the project

```bash
git clone https://github.com/fodekonte/incident-management-system.git
cd incident-management-system
docker compose up -d
```

### Access points

| Service | URL |
|---|---|
| Web application | http://localhost:8082 |
| Adminer (MySQL admin) | http://localhost:8083 |
| Mongo Express (MongoDB admin) | http://localhost:8084 |

The MySQL database is automatically initialized with the schema and sample data from the `db_init/` folder on first run.

## 📂 Project Structure
incident-management-system/

├── web/                  # PHP application (endpoints, logic, assets)

│   ├── index.php

│   ├── crear_incidencia.php

│   ├── incidencies.php

│   ├── detall_incidencia.php

│   ├── afegir_actuacio.php

│   ├── informe_tecnics.php

│   ├── informe_departaments.php

│   ├── estadistiques.php

│   ├── connexio.php          # MySQL connection

│   ├── connexio_mongo.php     # MongoDB connection

│   ├── logger.php             # Access logging middleware

│   └── ...

├── sql/init.sql          # Database schema and seed data

├── db_init/docs/          # MongoDB aggregation pipeline documentation

├── doc/                   # ER diagram and wireframes (Penpot)

└── docker-compose.yml

## 🗄️ Database Design

The relational schema (departments, employees, technicians, incidents, actions) was designed using an Entity-Relationship model and translated into MySQL tables with the corresponding primary and foreign keys. The full ER diagram is available in [`/doc`](./doc).

## 🎨 Design / Wireframes

Application screens were prototyped in Penpot:
👉 [View prototype](https://design.penpot.app/#/view?file-id=d59e570a-957f-8047-8007-eed93bd8e2e4&page-id=d59e570a-957f-8047-8007-eed93bd8e2e5&section=interactions&index=0&share-id=bdb38471-86c5-8118-8008-09361b10723d)

## 👥 Team

Developed as part of a 2-person team using SCRUM methodology (Taiga):
- **Fode Konte**
- **Jordi Mendoza**

## 📄 License

See [LICENSE](./LICENSE) for details.

## 🌐 Projecte desplegat

https://g12.daw.inspedralbes.cat

## 📸 Screenshots & Demo

🎥 [Ver demo en vídeo](https://www.youtube.com/watch?v=eNj1IjbN92Y) 
