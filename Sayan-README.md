# 📝ToDo Buddy - A Simple Task Management System

![Build Status](https://img.shields.io/badge/build-passed-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-v1.0.1-brightgreen)

## 📒 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Common Issues](#common-issues)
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

### Backend

![NodeJS](https://img.shields.io/badge/NODEJS-green)
![ExpressJS](https://img.shields.io/badge/EXPRESSJS-black)
![MYSQL](https://img.shields.io/badge/MYSQL-blue)

## Project Structure🧩
```
todo-buddy/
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
4. Navigate to the backend folder
```bash
cd backend
```
5. Install the dependencies for the backend
```bash
npm i
```
6. After installing, run the following command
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
- While connecting the backend with your database
    - check the username, password and the database, wrong credentials would fail to connect to the database. 
