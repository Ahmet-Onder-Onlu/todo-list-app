# To-Do List App

A desktop to-do list application written in Python with Tkinter. Users can sign up, log in and manage their own tasks, which are stored in text files. The interface is mainly in Turkish.

## Features

- User registration and login, with a limit of three failed attempts
- Create, edit and complete tasks
- Separate task list for each user
- Custom exceptions for empty titles, empty tasks and missing tasks

## Running

Requires Python 3 with Tkinter. No other packages are needed.

Before the first start, write the header line expected by the application to the user file:

```bash
printf '* * * * * User Registers * * * * *' > userRegisters.txt
python Design.py
```

## Project structure

| File | Purpose |
|---|---|
| `Design.py` | Interface and application entry point |
| `toDoList.py` | Task operations |
| `users.py` | Registration and login checks |
| `myExceptions.py` | Custom exceptions |
| `PersonalDatas.txt`, `userRegisters.txt` | Task and user storage |

This is a learning project. Passwords are stored as plain text, so do not use a real password.
