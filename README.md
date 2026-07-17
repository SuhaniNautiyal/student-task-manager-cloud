# Student Task Manager

A responsive task management application built with **React.js** that helps students organize academic tasks, track priorities, manage deadlines, and monitor task completion. The application provides an intuitive interface for creating, updating, searching, filtering, and managing daily tasks while using browser local storage for persistent data.

---

## Project Overview

Managing multiple assignments, projects, and deadlines can be challenging for students. This application simplifies task management by allowing users to organize their work based on priority, due dates, and completion status through an easy-to-use interface.

The application automatically stores task data in the browser, ensuring that tasks remain available even after refreshing or reopening the application.

---

## Features

- ✅ Add new tasks
- ✏️ Edit existing tasks
- 🗑️ Delete tasks
- ✔️ Mark tasks as completed or pending
- 🔍 Search tasks by name
- 📂 Filter tasks by status
  - All Tasks
  - Completed
  - Pending
- 🚩 Assign task priority
  - High
  - Medium
  - Low
- 📅 Set due dates for tasks
- 💾 Persistent storage using Browser Local Storage
- 📱 Responsive user interface

---

## Tech Stack

- React.js
- JavaScript (ES6)
- HTML5
- CSS3
- Browser Local Storage
- Git
- GitHub

---

## Project Structure

```
student-task-manager/
│
├── public/
│
├── src/
│   ├── App.js
│   ├── App.css
│   └── index.js
│
├── package.json
├── package-lock.json
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/SuhaniNautiyal/student-task-manager-cloud.git
cd student-task-manager-cloud
```

### Install Dependencies

```bash
npm install
```

### Run the Application

```bash
npm start
```

The application will run at:

```
http://localhost:3000
```

---

## Application Workflow

1. Create a task by entering its name.
2. Select the task priority.
3. Set an optional due date.
4. Add the task to the task list.
5. Search tasks using the search bar.
6. Filter tasks based on completion status.
7. Edit or delete existing tasks.
8. Mark tasks as completed when finished.
9. Task data is automatically saved in browser local storage.

---

## Key Functionalities

### Task Management

- Create tasks
- Update task details
- Delete tasks

### Priority Tracking

Tasks can be categorized as:

- High
- Medium
- Low

### Task Status

Track whether tasks are:

- Pending
- Completed

### Search & Filtering

Users can quickly locate tasks using:

- Task name search
- Status filters

### Persistent Storage

All task information is stored using **Browser Local Storage**, allowing data to persist across browser sessions without requiring a backend database.

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Building responsive user interfaces using React.js
- Managing application state with React Hooks
- Using Local Storage for client-side data persistence
- Implementing CRUD (Create, Read, Update, Delete) functionality
- Working with conditional rendering and filtering
- Developing reusable React components
- Creating an intuitive task management workflow

---

## Future Enhancements

- User authentication
- Cloud database integration
- Task categories
- Calendar view
- Notifications and reminders
- Drag-and-drop task organization
- Dark mode
- Dashboard with productivity analytics

---

## Author

**Suhani Nautiyal**

GitHub: https://github.com/SuhaniNautiyal
