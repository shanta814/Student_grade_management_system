# Student Grade Management System

A command-line Python program that records student marks, calculates grades and prints class reports.

## Features

- Records each student's name, roll number and marks in 5 subjects
- Calculates total, average, percentage, grade and pass/fail status
- Prints a grade report for every student
- Shows class statistics: pass/fail counts, class average, highest and lowest percentage
- Lists the top 3 performers
- Shows the average mark for each subject
- Searches for a student by name or roll number

## Requirements

- Python 3.6 or later
- No external libraries

## How to Run

Save the code as `grade_management.py`, then run:

```bash
python grade_management.py
```

On some systems the command is `python3`.

## Usage

1. Enter the number of students.
2. For each student, enter the name, roll number and marks out of 100 for 5 subjects.
3. Read the reports that are printed.
4. Type `y` to search for a student, or any other key to finish.

Search ignores letter case. It accepts part of a name or a full roll number, and shows only the first match.

### Example Input

```
How many students? 1

Student 1:
Name: asha rao
Roll Number: cs101
Enter marks (out of 100):
  Subject 1: 85
  Subject 2: 90
  Subject 3: 78
  Subject 4: 92
  Subject 5: 88
```

### Example Report

```
Name: Asha Rao
Roll No: CS101
Marks: [85.0, 90.0, 78.0, 92.0, 88.0]
Total: 433.00 | Average: 86.60 | Percentage: 86.60%
Grade: A | Status: Pass
```

## Grading Scale

| Percentage   | Grade |
|--------------|-------|
| 90 and above | A+    |
| 80 to < 90   | A     |
| 70 to < 80   | B     |
| 60 to < 70   | C     |
| 50 to < 60   | D     |
| Below 50     | F     |

A student **passes** with an overall percentage of 40 or more. This means a student scoring from 40 to below 50 gets grade **F** but status **Pass**. There is no minimum mark per subject.

## Known Limitations

- Entering `0` students crashes the program with a `ZeroDivisionError`.
- Non-numeric input for the student count or marks crashes the program.
- Marks outside 0 to 100 are accepted.
- Duplicate roll numbers are accepted.
- Spaces typed before or after a roll number are stored, so searching by that roll number may fail.
- A blank search matches the first student.
- Data is not saved after the program closes.

## Possible Improvements

- Validate all input
- Save records to a CSV file or database
- Allow editing and deleting records
- Split the code into functions
- Allow custom subject names
