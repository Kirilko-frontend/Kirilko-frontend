![header](https://capsule-render.vercel.app/api?type=waving\&color=gradient\&height=180\&section=header\&text=Hi+there!+I'm+Kyrylo\&fontSize=35\&animation=fadeIn\&fontAlignY=35)

[![Typing SVG](https://readme-typing-svg.herokuapp.com?size=22\&duration=4000\&color=F75C7E\&vCenter=true\&lines=Frontend+Developer;Aspiring+Full-Stack+Developer;React+%7C+Next.js+%7C+TypeScript;Node.js+%7C+NestJS+%7C+Docker;Always+learning+%26+building)](https://git.io/typing-svg)

💻 I'm a **Frontend Developer** with commercial experience building modern web applications.

🚀 Currently expanding my expertise into **backend development and full-stack engineering**.

⚛️ I enjoy building reusable UI components, integrating APIs, optimizing performance and creating interactive user experiences.

🧠 My goal is to understand applications **end-to-end** — from frontend interfaces to APIs, databases, containers and deployment.

---

## 🛠 Tech Stack

### 🎨 Frontend

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge\&logo=next.js\&logoColor=white)
![SolidJS](https://img.shields.io/badge/SolidJS-2C4F7C?style=for-the-badge\&logo=solid\&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge\&logo=redux\&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge\&logo=sass\&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)

### ⚙️ Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge\&logo=node.js\&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge\&logo=express\&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge\&logo=nestjs\&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge\&logo=prisma\&logoColor=white)

REST API • JWT Auth • WebSocket • Axios • Swagger

### 🗄️ Databases

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge\&logo=postgresql\&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge\&logo=mongodb\&logoColor=white)

### 🐳 DevOps & Deployment

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge\&logo=nginx\&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge\&logo=render\&logoColor=black)

Multi-stage builds • Docker volumes & networks • Health checks • Hot-reload dev environment • Cloud deployment

### 🧪 Testing

![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge\&logo=jest\&logoColor=white)

Jest • React Testing Library • Unit Testing • Integration Testing

### 🔧 Tools

Git • GitHub • Docker • Vite • npm • ESLint • Prettier • Postman • Figma • pgAdmin

---

## 💼 Experience

### Frontend Developer — Verba GTA

**Sep 2025 – Mar 2026**

* 🚀 Delivered **50%+ of 40+ interfaces** from Figma using TypeScript and SolidJS
* 🧩 Created around **20 reusable UI components** and layouts
* ⚡ Reduced data loading time from **~7s to ~3s (57%)**
* 🎮 Delivered approximately **70% of mini-games**
* 🔌 Integrated real-time application data using **WebSockets**
* 🐛 Debugged and eliminated UI freezes during interactive features
* 🧹 Improved maintainability by reducing code duplication and centralizing shared utilities

### Frontend Developer — Freelance

**May 2025 – Dec 2025**

* 🎨 Delivered approximately **100 websites** from Figma and PSD designs
* 📱 Built responsive interfaces for desktop, tablet and mobile
* ⚡ Reduced website loading time from **~7s to ~2s (71%)**
* 🧩 Implemented **100+ custom UI features**
* ♻️ Created reusable UI blocks and components

---

## 🚀 Featured Projects

### 📊 DevTrack — Full-Stack Job Application Tracker

A full-stack application for managing the job search process: companies, vacancies, interviews and resumes. Containerized with Docker and deployed to the cloud.

**React • TypeScript • NestJS • PostgreSQL • Prisma • Docker • Swagger**

* Track vacancies with statuses and status history
* Manage companies and schedule interviews
* Attach and manage resume files
* Dashboard with application statistics
* Cookie-based JWT authentication with per-user data isolation
* REST API documented with Swagger
* Runs with one command via Docker Compose (PostgreSQL, backend, frontend)
* Deployed on Render (Docker web service, managed PostgreSQL, static frontend)

[Live demo](https://devtrack-frontend-e0ru.onrender.com)

[Frontend](https://github.com/Kirilko-frontend/devtrack-frontend) • [Backend](https://github.com/Kirilko-frontend/devtrack-backend) • [Docker setup](https://github.com/Kirilko-frontend/devtrack)

---

### 🐳 DevTrack Docker Setup

Infrastructure repository that runs the whole DevTrack stack locally with a single command.

**Docker • Docker Compose • PostgreSQL • Nginx • Prisma Migrations**

* Multi-stage Dockerfiles for the NestJS backend and the React frontend (nginx serves the static build)
* Compose stack with PostgreSQL health check, one-off migration service and ordered startup
* Named volumes for database data and uploaded files
* Backend runs as a non-root user and exposes a `/health` endpoint used by a container health check
* Separate development stack with hot reload for both frontend and backend
* Environment variables kept out of images and out of Git (`.env.example` as a template)

[Repository](https://github.com/Kirilko-frontend/devtrack)

---

### 🌐 Personal Portfolio

A personal portfolio built with React and TypeScript, focused on responsive UI, reusable components and interactive user experience.

**React • TypeScript • SCSS Modules • i18next**

[![Portfolio](https://github-readme-stats.vercel.app/api/pin/?username=Kirilko-frontend\&repo=Portfolio\&theme=radical)](https://github.com/Kirilko-frontend/Portfolio)

[Live Demo](https://portfolio-chi-six-34.vercel.app/)

---

### 🚗 RentalCar

A React application for browsing, filtering and viewing rental cars using external API data.

**React • Redux Toolkit • React Router • Tailwind CSS • Axios**

[![RentalCar](https://github-readme-stats.vercel.app/api/pin/?username=Kirilko-frontend\&repo=RentalCar\&theme=radical)](https://github.com/Kirilko-frontend/RentalCar)

---

### 🎮 DIVelopers JS Project

A responsive JavaScript project developed collaboratively by a team of around five developers.

**JavaScript • HTML • CSS • Git**

* Responsive layouts for desktop, tablet and mobile
* Team-based Git workflow
* Collaborative frontend development

[![DIVelopers](https://github-readme-stats.vercel.app/api/pin/?username=kulakaa073\&repo=DIVelopers-js-project\&theme=radical)](https://github.com/kulakaa073/DIVelopers-js-project)

[Live Demo](https://kulakaa073.github.io/DIVelopers-js-project/)

---

## 🎯 Current Focus

Currently focused on becoming a stronger **Full-Stack Developer** by building applications that connect frontend, backend, APIs, databases and deployment.

### 🔭 Currently Building

**DevTrack** — a full-stack job application tracker built with:

`React` `TypeScript` `NestJS` `PostgreSQL` `Prisma` `Docker` `Swagger`

The project is helping me deepen my understanding of:

* REST API design
* Backend architecture
* Database modeling and migrations
* Authentication and authorization
* File handling
* Frontend ↔ Backend integration
* Containerization and cloud deployment

---

## 🎯 What I'm Interested In

* ⚛️ Modern frontend architecture
* 🖥️ Full-stack web development
* 🔌 API design and integrations
* 🗄️ Databases and data modeling
* ⚡ Performance optimization
* 🧩 Reusable and maintainable architecture
* 🧪 Automated testing
* 🐳 Docker and CI/CD (next up: GitHub Actions)
* 🚀 Learning new technologies

---

## 🌍 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/kyrylo-kakulia-3557b9371/)

[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge\&logo=telegram\&logoColor=white)](https://t.me/scally1603)

---

![Profile Views](https://komarev.com/ghpvc/?username=Kirilko-frontend\&color=blueviolet\&style=for-the-badge)

⭐️ **Always learning. Always building. Growing from Frontend towards Full-Stack.**
