<div align="center">

# 🔎 FindIt AI

### Find it. Claim it. Get it back.

**An AI-assisted campus Lost & Found platform built to help students reconnect with their belongings.**

![Project](https://img.shields.io/badge/Project-Campus%20Lost%20%26%20Found-3158D5?style=for-the-badge)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-3C873A?style=for-the-badge&logo=node.js&logoColor=white)

</div>

---

## 🏫 About FindIt AI

FindIt AI is a campus-focused Lost & Found web application created to make reporting, discovering, and claiming misplaced belongings easier for students.

The project was built around a simple idea:

> **What if finding a lost item on campus could be as easy as searching for it online?**

Instead of depending only on notice boards, group chats, or word of mouth, students can use one organized platform to report lost belongings, list found items, browse reports, and submit claims.

The current design is inspired by **The NorthCap University campus**, with a clean blue-and-white interface and a responsive layout.

<div align="center">
  <img src="frontend/public/ncu-campus.jpg.jpg" alt="The NorthCap University campus" width="100%" />
  <sub>Campus visual used in the FindIt AI interface</sub>
</div>

## ✨ Features

| Feature | Description |
|---|---|
| 🔴 Report Lost Items | Submit details about belongings that have been lost. |
| 🟢 Report Found Items | List items found around campus. |
| 🤖 AI Match Assistant | Help identify possible matches between lost and found reports. |
| 🔍 Browse & Search | Explore reports and search by item, category, or location. |
| 📋 Claim Item | Submit a claim for a found belonging. |
| 🔄 Interactive Claim Flow | A 3D card-flip claim experience. |
| 👤 My Claims | Track submitted claims and their status. |
| 🛡️ Admin Claims | Allow admins to review, approve, or reject claims. |
| 🌓 Theme Toggle | Switch between light and dark appearance. |
| 📱 Responsive Interface | Use the application across desktop, tablet, and mobile screens. |

## 🔄 How It Works

<div align="center">

**Report a Lost / Found Item** → **Browse or Search** → **Find a Possible Match** → **Submit a Claim** → **Admin Review** → **Item Returned**

</div>

## 🖥️ Screenshots

The application currently includes these main screens:

- **Home** — Project introduction and quick actions to report or browse items.
- **Report Item** — Form for submitting a lost or found item.
- **Browse Items** — Search and explore campus lost-and-found reports.

> Screenshot gallery will be added here with the original application captures.

## 🧰 Technology Stack

### Frontend
- React 19
- Vite
- JavaScript (ES Modules)
- CSS

### Backend
- Node.js
- Express 5
- SQLite with better-sqlite3
- bcrypt
- CORS

### Development
- Git & GitHub
- npm

## 📁 Project Structure

```text
FindIt-AI/
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── findit.db
├── frontend/
│   ├── public/
│   │   ├── favicon.svg
│   │   ├── icons.svg
│   │   └── ncu-campus.jpg.jpg
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js
- npm

### 1. Clone the repository

```bash
git clone https://github.com/ShrujalPanat/FindIt-AI.git
cd FindIt-AI
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Start the backend

The backend package currently does not define a start script. Start the server directly:

```bash
node server.js
```

### 4. Install frontend dependencies

Open a second terminal:

```bash
cd frontend
npm install
```

### 5. Start the frontend

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal.

## 🎓 What I Learned

FindIt AI is my first complete website project as a B.Tech Computer Science and Engineering student. Building it helped me gain practical experience with:

- React components and frontend application structure
- Connecting a frontend to a backend API
- Form handling and validation
- Authentication-related workflows
- Database integration
- Responsive layouts and CSS styling
- Interactive UI elements and theme switching
- Debugging and maintaining a full-stack project
- Git and GitHub workflows

This project was also a reminder that development involves iteration: building a feature, testing it, finding issues, and improving it.

## 🔭 Future Improvements

Ideas I would like to explore in future iterations:

- 📸 Image-based item matching
- 📍 Campus map and location support
- 🔔 Notifications for possible matches and claim updates
- 📧 Email notifications
- 🧑‍💼 Improved admin dashboard and analytics
- 🔐 Further authentication and security improvements
- 🏫 Support for multiple campuses
- 📊 Lost-and-found statistics and trends

## 👨‍💻 Creator

**Shrujal Panat**  
First-Year B.Tech Computer Science & Engineering Student  
The NorthCap University · Session 2026–27

---

<div align="center">

**FindIt AI — Every item has a way home.**

*Built as a student project and as a step forward in my development journey.*

</div>
