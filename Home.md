
Welcome to the **Schooltracker** Wiki! This space provides in-depth documentation for developers and collaborators. Use the links below to explore specific topics, from environment setup to contribution guidelines.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Getting Started](#getting-started)  
3. [Key Documentation](#key-documentation)  
4. [Contribution Guidelines](#contribution-guidelines)

---

## Project Overview

Schooltracker is a web application designed to simplify the process of applying to schools internationally. Users can:

- Track applications, deadlines, and requirements  
- Upload and manage documents in one place  
- Receive notifications and reminders for key milestones  
- View a dashboard with progress analytics  
- Search an international school directory  

The **frontend** is built with React, TypeScript, Vite, and Tailwind CSS. The **backend** uses Django, Supabase Postgres, and Supabase Authentication. For more details on architecture and features, check out our documentation links below.

---

## Getting Started

To get started quickly:

1. **Clone the Repository**  
   ```bash
   git clone git@github.com:DevaWinner/schooltracker.git
   ```
2. **Install Dependencies**  
   - For the frontend (in `frontend/`): `npm install`  
   - For the backend (in `backend/`): `pip install -r requirements.txt`

3. **Set Up Environment Variables**  
   - Update `.env` in both `frontend` and `backend` directories.
   - Edit values as necessary (database credentials, API keys, etc.).

4. **Start the Development Servers**  
   - Frontend: `npm run dev` (inside `frontend/`)  
   - Backend: `python manage.py runserver` (inside `backend/`)

---

## Key Documentation

- **[Frontend Setup Guide](./Frontend-Development-Documentation)**  

- **[Backend Setup Guide](./Backend-Development-Documentation)** 

- **[Git Flow Guidelines](./Git-Flow-Branching-Guidelines)**


- **[Project Board](https://github.com/users/DevaWinner/projects/9)** 

---

## Contribution Guidelines

1. **Branching Strategy**  
   - We use a simplified [Git Flow model](./Git-Flow-Branching-Guidelines) with `main`, `develop`, and feature/hotfix branches.

2. **Pull Requests**  
   - Always create a PR from your feature branch into `develop` (or `main` if it’s a hotfix).  
   - Provide clear descriptions and link any relevant issues/tickets.

3. **Code Reviews**  
   - At least one team member must review and approve your PR before merging.

4. **Update Card Progress**  
   - Be sure to update the progress of every task card as you work on the project.

