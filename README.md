# 📘 Student Project Management System (Full Stack)

````md
# 🎓 Student Project Management System

A Full-Stack Web Application developed to manage academic projects between Students, Supervisors, and Admin.

This system allows:
- Supervisors to create and manage projects
- Students to select and work on projects
- Admin to monitor the entire workflow

---

# 🏗️ Tech Stack

## 🔹 Frontend
- Angular
- TypeScript
- Bootstrap
- HTML & CSS
- Angular Services & Routing

## 🔹 Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- CORS

---

# 📂 Project Structure

STUDENT PROJECT MANAGEMENT SYSTEM/
│
├── miniproject/
│   │
│   ├── backend/
│   │   ├── app.js
│   │   ├── protect.js
│   │   ├── students.js
│   │   ├── studentlogin.js
│   │   ├── supervisors.js
│   │   ├── supervisorslogin.js
│   │   ├── projects.js
│   │   ├── groupdetails.js
│   │   └── package.json
│   │
│   └── frontend/
│       ├── src/
│       │   ├── app/
│       │   │   ├── admindashb/
│       │   │   ├── supervisordashb/
│       │   │   ├── studentdashb/
│       │   │   ├── logina/
│       │   │   ├── loginst/
│       │   │   ├── loginsu/
│       │   │   ├── app.module.ts
│       │   │   ├── app-routing.module.ts
│       │   │   └── app.component.ts
│       │   │
│       │   └── services/
│       │       ├── admindashb.service.ts
│       │       ├── supervisordashb.service.ts
│       │       ├── studentdashb.service.ts
│       │       ├── loginst.service.ts
│       │       └── loginsu.service.ts
│       │
│       └── package.json
│
└── README.md

---

# 👥 User Roles & Functionalities

## 🔐 1️⃣ Admin

- Only one Admin account exists
- Admin Login page
- View overall system data
- Monitor:
  - Students
  - Supervisors
  - Projects
- Manage system workflow

---

## 👨‍🏫 2️⃣ Supervisor

### Features:
- Login as Supervisor
- Create new projects
- Host project topics
- View all created projects
- Monitor if project is selected (`selected = true`)
- Approve project (`status = true`)
- View approved projects list
- Add remarks
- Contact students using:
  - Email
  - Phone number

---

## 👨‍🎓 3️⃣ Student

### Features:
- Login as Student
- View all available projects
- Select project of interest
- Choose Individual or Group
- Enter group member details
- Update project progress
- Supervisor monitors progress

---

# 🔄 Project Workflow

1. Supervisor creates project.
2. Project appears in student dashboard.
3. Student selects project.
4. `selected` field becomes true.
5. Supervisor approves project.
6. `status` becomes true.
7. Student updates progress.
8. Supervisor monitors and adds remarks.
9. Admin oversees entire system.

---

# 🗄️ Database Collections

## Students
- _id
- name
- phone
- email

## StudentLogins
- name
- password

## Supervisors
- _id
- name
- phone
- email

## SupervisorLogins
- name
- password

## Projects
- _id
- name
- description
- supervisor
- selected (Boolean)
- status (Boolean)

## GroupDetails
- _id
- name
- description
- supervisor
- s1Id
- s2Id
- s3Id
- phone
- email
- status

---

# 🚀 How To Run The Project

---

## 🔹 1️⃣ Backend Setup

Navigate to backend:

```bash
cd miniproject/backend
````

Install dependencies:

```bash
npm install
```

Start server:

```bash
node app.js
```

Backend runs on:

```
http://localhost:3000
```

Make sure MongoDB is running locally.

---

## 🔹 2️⃣ Frontend Setup

Navigate to frontend:

```bash
cd miniproject/frontend
```

Install dependencies:

```bash
npm install
```

Run Angular app:

```bash
ng serve
```

Frontend runs on:

```
http://localhost:4200
```

---

# 🔐 Authentication

* JWT is used for authentication.
* After login, a token is generated.
* Token must be sent in request headers:

```
Authorization: Bearer <token>
```

* Protected endpoints verify the token.

---

# ✨ Key Features

✔ Role-Based Access Control
✔ Project Hosting & Selection
✔ Group/Individual Project Handling
✔ Supervisor Approval Workflow
✔ Project Status Tracking
✔ JWT Authentication
✔ MongoDB Integration
✔ Angular Services for API communication

---

# 📸 Application Screens

* Admin Login Page
* Admin Dashboard
* Supervisor Login
* Supervisor Dashboard
* Approved Projects List
* Student Login
* Student Dashboard

---
# Sample Outputs
![alt text](image.png)
![alt text](image-1.png)

---

# 🎓 Academic Purpose

This project was developed as part of academic coursework to demonstrate:

* Full-Stack Web Development
* REST API Design
* Database Integration
* Authentication using JWT
* Angular Routing & Services
* Role-Based Workflow Management

---

# 👨‍💻 Author

Suhail Afroz
