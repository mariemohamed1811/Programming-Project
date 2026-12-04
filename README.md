# Library Management System (C++ Console Application)

## Project Overview
A simple, menu-driven C++ console application developed in **Visual Studio** for the Programming Course Project at **Innovation University (Faculty of Computers and Information Technology)**. The system simulates basic library operations, allowing users to view available books, borrow books, return books, and calculate late return fines automatically.

## Features & Programming Concepts Used
- **Interactive Menu (`do-while` & `switch`):** Keeps the main menu running until the user chooses Exit, handling choices cleanly with `case`, `break`, and `default`.
- **Variables & Constants:** Uses `const` values for the total number of books (`NUM_BOOKS = 5`), allowed loan period (`LOAN_PERIOD = 7` days), and daily fine rate (`FINE_PER_DAY = 5.0` EGP), alongside arrays (`string`, `bool`) to track book titles and availability.
- **Loops (`for`):** Iterates through the library catalog to display each book's number, title, and availability status (`Available` / `Borrowed`).
- **Decision Making (`if` / `else` & `nested if`):**
  - Checks if a book is available before borrowing or already borrowed before returning.
  - Calculates late days and fines when a book exceeds the 7-day loan period, including a **nested `if`** warning when the fine exceeds 20 EGP.
  - Uses compound logical operators (`&&`, `||`) for validation and exit summary notes.
- **Input Validation:** Handles invalid menu selections, non-numeric inputs (`cin.fail()`), out-of-range book numbers, and negative days kept, prompting the user to re-enter valid values.

## How to Run (Visual Studio)
1. Download or clone this repository.
2. Open **Visual Studio** and create/open a C++ Console Application project.
3. Add the `.cpp` source file (`LibrarySystem.cpp` / `ConsoleApplication1.cpp`) to the project.
4. Press **Ctrl + F5** (Start Without Debugging) to compile and run the application.

## Team Members
- [اكتبي الاسم الكامل 1] - ID: [رقم الطالب 1]
- [اكتبي الاسم الكامل 2] - ID: [رقم الطالب 2]
- [اكتبي الاسم الكامل 3] - ID: [رقم الطالب 3]
- [اكتبي الاسم الكامل 4 - إن وجد] - ID: [رقم الطالب 4]
- [اكتبي الاسم الكامل 5 - إن وجد] - ID: [رقم الطالب 5]
