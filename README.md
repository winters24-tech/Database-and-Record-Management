# Student Record Manager

This project was created for **Computer Science 113: Programming in Python**. It is a simple command-line Student Record Manager built with Python and SQLite.

The application allows users to manage student records through an interactive menu. Users can **add, view, update, and delete** student information stored in a local SQLite database.

## Features

* Add new student records with a name, major, and GPA
* View all stored student records
* Update a student's major and GPA
* Delete student records using a student ID
* Automatically create and connect to a SQLite database

## Technologies Used

* Python 3
* SQLite
* Python `sqlite3` library
* SQL

This project demonstrates fundamental programming and database concepts, including functions, loops, conditional statements, user input, exception handling, SQL queries, and CRUD (Create, Read, Update, Delete) operations.

The database is stored locally in a file named `students.db`, which is automatically created when the program runs. The project was designed to provide hands-on experience connecting a Python application to a database and using SQL to manage stored information.

### How to Run

Clone the repository, navigate to the project folder, and run:

```bash
python student_manager.py
```

The program will display the Student Record Manager menu and prompt the user to select an action.
