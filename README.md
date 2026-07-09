# 📝 Python To-Do List Application

A simple and beginner-friendly **Command Line Interface (CLI)** To-Do List application built with **Python**. This project allows users to manage daily tasks efficiently by adding, viewing, completing, and deleting tasks. All task data is stored in a **JSON** file, providing persistent storage even after the program is closed.

---

## 📌 Features

- ➕ Add new tasks
- 📋 View all tasks
- ✅ Mark tasks as completed
- 🗑️ Delete tasks
- 💾 Automatic task saving using JSON
- ✔️ Simple menu-driven interface
- ⚠️ Input validation and exception handling
- 🔄 Persistent storage between program executions

---

## 🛠️ Technologies Used

- Python 3
- JSON
- File Handling
- OS Module

---

## 📁 Project Structure

```
todo-list/
│── main.py          # Main application
│── tasks.json       # Stores task data
└── README.md        # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x installed on your computer

Check your Python version:

```bash
python --version
```

or

```bash
python3 --version
```

---

## ▶️ Running the Application

1. Clone this repository

```bash
git clone https://github.com/your-username/todo-list.git
```

2. Navigate to the project folder

```bash
cd todo-list
```

3. Run the program

```bash
python main.py
```

or

```bash
python3 main.py
```

---

## 💻 Sample Output

```
===== TO-DO LIST MENU =====

1. Add Task
2. View Tasks
3. Mark Task as Done
4. Delete Task
5. Exit

Choose an option (1-5):
```

---

## 📖 How It Works

### Add Task

- Enter a task title.
- The task is saved in `tasks.json`.

### View Tasks

Displays all tasks with their completion status.

Example:

```
1. [✗] Complete Python Assignment
2. [✓] Submit Resume
```

### Mark Task as Done

- Select the task number.
- The task status changes from **Not Completed** to **Completed**.

### Delete Task

- Select the task number.
- The task is permanently removed.

---

## 📂 Data Storage

Tasks are stored in a JSON file in the following format:

```json
[
    {
        "title": "Complete Python Assignment",
        "done": false
    },
    {
        "title": "Submit Resume",
        "done": true
    }
]
```

---

## 🧠 Concepts Used

- Functions
- Lists
- Dictionaries
- JSON Serialization
- File Handling
- Exception Handling
- Modular Programming
- CRUD Operations
- CLI Application Development

---

## 🎯 Learning Outcomes

Through this project, you will learn:

- Building a menu-driven application
- Reading and writing JSON files
- Working with lists and dictionaries
- Error handling using try-except
- Organizing code into reusable functions
- Implementing CRUD operations in Python

---

## 🔮 Future Enhancements

- 🔍 Search tasks
- ✏️ Edit existing tasks
- 📅 Due dates
- ⭐ Task priorities
- 📂 Categories
- 🎨 Colorful terminal interface
- 🖥️ GUI using Tkinter
- 🗄️ SQLite database support
- ☁️ Cloud synchronization

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```
git checkout -b feature-name
```

3. Commit your changes

```
git commit -m "Add new feature"
```

4. Push to the branch

```
git push origin feature-name
```

5. Open a Pull Request

---

## 📜 License

This project is open source and available under the **MIT License**.

---

## 👨‍💻 Author

**Ayush Kamble**

- GitHub: https://github.com/Kambleayush

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
