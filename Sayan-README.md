# 📝ToDo Buddy - A Simple Task Management System

![Build Status](https://img.shields.io/badge/build-passed-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-v1.0.1-brightgreen)

## 📒 Table of Contents
- [Overview](#overview📌)
- [Features](#features⚙️)
- [Tech Stack](#tech-stack🧑‍💻)
- [Project Structure](#project-structure🧩)
- [Getting Started](#getting-started👟)
- [Common Issues](#common-issues❗)
---
## Overview📌
ToDo Buddy is a lightweight and intuitive task management system designed to help users organize their daily activities efficiently. Whether it's personal tasks, work items, or reminders, ToDo Buddy provides a clean and minimal interface where users can create, categorize, update, and track their tasks.

## Features⚙️
- ➕ **Add Tasks**
- 🗑️ **Delete Task**
- ✏️ **Edit Task**
- 🔍 **Filtering Tasks**
- 💾 **Saving the Tasks**

## Tech Stack🧑‍💻
### Frontend

![React](https://img.shields.io/badge/REACT-blue)
![Vite](https://img.shields.io/badge/VITE-yellow)
![Tailwind](https://img.shields.io/badge/TAILWIND-lightblue)
![Axios](https://img.shields.io/badge/AXIOS-orange)
![ReactRouter](https://img.shields.io/badge/REACT_ROUTER-red)

### Backend

![NodeJS](https://img.shields.io/badge/NODEJS-green)
![ExpressJS](https://img.shields.io/badge/EXPRESSJS-black)
![MYSQL](https://img.shields.io/badge/MYSQL-blue)

## Project Structure🧩
```
todo-buddy/
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── TaskItem.jsx
│   │   │   ├── TaskList.jsx
│   │   │   └── AddTaskForm.jsx
│   │   ├── pages/
│   │   │   └── Home.jsx
│   │   ├── App.jsx
│   │   └── index.jsx
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   └── taskRoutes.js
│   │   ├── controllers/
│   │   │   └── taskController.js
│   │   ├── models/
│   │   │   └── Task.js
│   │   ├── config/
│   │   │   └── db.js
│   │   └── server.js
│   ├── package.json
│   └── .env
│
└── README.md
```

## Getting Started👟

### Pre-Requisites✅
To run this application the following would be required
- `NodeJS version > 18 (LTS)`
- `MySQL version > 6`
- `Git`

### Setup Instructions🛠️
1. Download and install MySQL in your system.
2. Clone the repo into your local machine
```bash
git clone https://github.com/sayanbose-100/todoBuddy.git
```
3. Navigate to the folder where the repo is cloned
```bash
cd <path_to_the_folder>/todoBuddy
```
4. First install all the dependencies for the Frontend (Client)
```bash
cd frontend
npm i
```
5. After all the dependencies are installed correctly, run the following command
```bash
npm run dev

# your frontend app should start in localhost:4700
```
6. Navigate to the backend folder
```bash
cd ../backend
```
7. Install the dependencies for the backend
```bash
npm i
```
8. After installing, run the following command
```bash
npm run start

# this will start the backend at the port localhost:3000
```


### API Usage📍
1. *Create a new task*

    **POST** `/api/tasks`

    *Sample Request Body*
    ```JSON
    {
    "title": "Buy groceries",
    "description": "Milk, bread, eggs",
    }
    ```
2. *Get All Tasks*

    **GET** `/api/tasks`
    
    *Sample Response*
    ```JSON
    [
        {
            "id": "1",
            "title": "Buy groceries",
            "description": "Milk, bread, eggs",
            "completed": false
        }
    ]
    ```
3. *Edit a Task*

    **PUT** `/api/tasks/:id`

    *Sample Request Body*
    ```JSON
    {
        "title": "Buy groceries",
        "completed": true
    }
    ```
## Common Issues❗
Some common issues that might occur
- While running the MySQL, it might prompt that port **3306** is already in ***use***.
    - Check the services running in your machine and close the service running in that port
- Make sure the frontend and backend is not running on the same port, otherwise the application will throw an error while running the frontend and backend.
- While connecting the backend with your database
    - check the username, password and the database, wrong credentials would fail to connect to the database. 