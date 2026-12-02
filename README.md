College Student Data Management System

A Python and MySQL-based application designed to manage college student records, academic information, and fee details efficiently.

📌 Introduction

The College Student Data Management System is a database-driven project developed to simplify the management of student information in educational institutions.

The system stores student records digitally and provides operations for adding, viewing, updating, and deleting student information. It also includes fee management functionality and academic marks management features using Python, MySQL, and Excel.

The main objective of this project is to reduce manual record-keeping and make student data management more organized and efficient.

✨ Features

1. Student Management

- Add new student records.
- View student details using registration number.
- Update student information.
- Delete student records.
- Store personal and academic information.

2. Fee Management

- Automatic fee calculation for supported courses.
- Record student fee payments.
- Track total fees, paid fees, and remaining fees.
- Prevent payments exceeding the remaining fee amount.

3. Academic Management

- HOD-related student record generation.
- Export student information into Excel.
- Class-teacher functionality for entering:
  - Session 1 marks.
  - Session 2 marks.
  - Mid-Term marks.
- Enter marks for individual students or multiple students.
- Record absent students.

🛠️ Technologies Used

Technology| Purpose
Python| Main programming language
MySQL| Database management
Pandas| Data handling and Excel operations
NumPy| Handling missing values
OpenPyXL| Excel file operations
VS Code| Development environment

📂 Project Structure

college-student-management-system/
│
├── main.py
├── student_under_hod.xlsx
└── README.md

⚙️ Requirements

Install the following Python libraries:

pip install pandas numpy mysql-connector-python openpyxl

Additional requirements:

- Python 3.x
- MySQL Server
- Visual Studio Code (recommended)

🚀 Installation and Setup

Step 1: Clone the repository

git clone https://github.com/ankitchchauhan1-byte/collage-student-manaement-system-.git

Step 2: Open the project folder

cd collage-student-manaement-system-

Step 3: Install dependencies

pip install pandas numpy mysql-connector-python openpyxl

Step 4: Configure MySQL

- Install and start MySQL Server.
- Configure your MySQL username and password in "main.py".
- Ensure the MySQL user has permission to create and access the database.

The application creates the "collage" database and the "student" table automatically when the database connection succeeds.

Step 5: Run the application

python main.py

🗄️ Database Information

Database Name: "collage"

Table Name: "student"

The student table stores information such as:

- Registration Number
- Student Name
- Father's Name
- Mother's Name
- Course
- Admission Year
- Total Fee
- Paid Fee
- Remaining Fee
- Gender
- Date of Birth
- Email
- Address
- Mobile Number

📸 Screenshots

Add screenshots of your application here to demonstrate its functionality.

Suggested screenshots:

1. Student Registration
2. Student Details
3. Fee Submission
4. Student Information Update
5. Excel Student Records

Example:

![Student Management System](assets/student-management.png)

🔮 Future Improvements

The following features can be added in future versions:

- Login and authentication system.
- Graphical User Interface (GUI).
- Advanced student search functionality.
- Attendance management system.
- Complete examination and result management.
- Improved database security.
- Report generation and analytics.

🎯 Project Objective

The objective of this project is to develop a simple and effective student data management application that demonstrates the practical implementation of Python programming, object-oriented programming, database connectivity, SQL operations, and Excel-based data handling.

👨‍💻 Author

Ankit Chauhan

GitHub: "ankitchchauhan1-byte" (https://github.com/ankitchchauhan1-byte)

📜 License

This project is developed for educational and learning purposes.
