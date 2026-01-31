# Student–Course Roster Management System (Python & SQLite)

## Project Overview
This project is a backend Student–Course Roster Management System built using Python and SQLite.  
It reads enrollment data from a JSON file and stores it in a normalized relational database using a many-to-many relationship.

The system demonstrates database design, data normalization, and efficient SQL operations commonly used in backend development.

---

## Technologies Used
- Python 3
- SQLite
- SQL (INSERT, SELECT, UPDATE)
- JSON parsing
- Relational database design

---

## Database Design
The database consists of three tables:

### User
| Column | Type | Description |
|------|------|-------------|
| id | INTEGER | Primary Key |
| name | TEXT | Unique student name |

### Course
| Column | Type | Description |
|------|------|-------------|
| id | INTEGER | Primary Key |
| title | TEXT | Unique course name |

### Member
| Column | Type | Description |
|------|------|-------------|
| user_id | INTEGER | References User |
| course_id | INTEGER | References Course |
| role | INTEGER | Student role (e.g., instructor / learner) |

- Uses a composite primary key `(user_id, course_id)`
- Implements a **many-to-many relationship**

---

## How the Program Works
1. Reads student enrollment data from a JSON file
2. Inserts unique users into the `User` table
3. Inserts unique courses into the `Course` table
4. Links users and courses through the `Member` table
5. Prevents duplicate records using `INSERT OR IGNORE`
6. Updates roles using `INSERT OR REPLACE`

---

## How to Run the Project
1. Ensure Python 3 is installed
2. Place `roster_data.json` in the same folder
3. Run the program:

```bash
python roster.py
