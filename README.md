# 📝 Exam Invigilation Portal

A database-driven examination management system developed using **Oracle SQL and PL/SQL** to automate invigilator allocation, examination scheduling, room management, and student monitoring during examinations.

The system helps educational institutions efficiently manage examination activities while minimizing scheduling conflicts and manual administrative work.

---

## 🚀 Features

### 👨‍🏫 Invigilator Management

* Add and manage invigilator details.
* Assign invigilators to examination halls.
* Prevent duplicate invigilator assignments.
* Track invigilator schedules.

### 🏫 Examination Hall Management

* Store examination hall information.
* Manage seating capacities.
* Allocate rooms based on student strength.
* Monitor room availability.

### 📅 Examination Scheduling

* Schedule examinations for different subjects.
* Manage exam dates and timings.
* Avoid scheduling conflicts.
* Generate examination timetables.

### 👨‍🎓 Student Management

* Store student information.
* Register students for examinations.
* Allocate students to examination halls.
* Maintain attendance records.

### 📊 Reports and Analytics

* Generate invigilator duty reports.
* Display examination schedules.
* View hall allocations.
* Generate attendance reports.

---

## 🛠 Technologies Used

| Technology           | Purpose                       |
| -------------------- | ----------------------------- |
| Oracle Database      | Data Storage                  |
| SQL                  | Database Queries              |
| PL/SQL               | Business Logic and Procedures |
| Oracle SQL Developer | Development Environment       |
| Triggers             | Automation                    |
| Cursors              | Data Processing               |
| Stored Procedures    | Task Execution                |

---

## 🗄 Database Tables

* `STUDENTS`
* `INVIGILATORS`
* `EXAMS`
* `EXAM_HALLS`
* `ALLOCATIONS`
* `ATTENDANCE`
* `SUBJECTS`

---

## ⚙️ PL/SQL Components

### Stored Procedures

* Allocate invigilators automatically.
* Assign examination halls.
* Generate schedules.

### Functions

* Calculate hall occupancy.
* Verify invigilator availability.
* Check room capacity.

### Triggers

* Prevent duplicate assignments.
* Update attendance records automatically.
* Validate examination schedules.

### Cursors

* Iterate through examination schedules.
* Process hall allocation data.
* Generate reports.

---

## 📂 Project Structure

```text
exam-invigilation-portal/
│
├── tables.sql
├── insert_data.sql
├── procedures.sql
├── functions.sql
├── triggers.sql
├── views.sql
├── sample_queries.sql
├── README.md
└── screenshots/
```

---

## ▶️ How to Run

### Step 1: Create Tables

```sql
@tables.sql
```

### Step 2: Insert Sample Data

```sql
@insert_data.sql
```

### Step 3: Create Procedures, Functions and Triggers

```sql
@procedures.sql
@functions.sql
@triggers.sql
```

### Step 4: Execute Sample Queries

```sql
@sample_queries.sql
```

---

## 🔒 Constraints and Validation

* Primary Key Constraints
* Foreign Key Constraints
* Unique Constraints
* Check Constraints
* Not Null Constraints

These ensure data consistency and integrity across the system.

---

## 📈 Future Enhancements

* Web interface using Oracle APEX.
* Faculty login module.
* Email notifications for invigilators.
* Real-time attendance monitoring.
* Automatic seating arrangement generation.

---

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

* Oracle Database Management
* SQL Query Optimization
* PL/SQL Programming
* Stored Procedures and Functions
* Triggers and Cursors
* Database Normalization
* Transaction Management

---

## 👨‍💻 Author

**Varshith Reddy Surakanti**

B.Tech Computer Science and Engineering (Data Science and Machine Learning)

Lovely Professional University

---

⭐ If you found this project useful, consider giving it a star on GitHub!
