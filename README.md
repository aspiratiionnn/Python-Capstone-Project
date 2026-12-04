# Smart Attendance Tracker

**A Python-Based Student Attendance Management System**

## Project Overview

The Smart Attendance Tracker is a Python-based project designed to manage and analyse student attendance automatically. It helps maintain attendance records, calculate attendance percentages, identify students who fall below the minimum attendance requirement, and analyse attendance patterns across different subjects and class days.

The project uses Object-Oriented Programming (OOP), CSV file handling, dictionaries, lists and custom exception handling to create a structured and reliable attendance management system.

The dataset used in this project is synthetic and was generated for demonstration purposes.

## Project Objectives

- To maintain attendance records of students across multiple subjects.
- To calculate individual and overall attendance percentages.
- To identify students falling below the 75% attendance requirement.
- To compare attendance across different subjects.
- To analyse day-wise attendance patterns.
- To store and retrieve attendance records using CSV files.
- To handle invalid roll numbers using custom exception handling.

## Project Details

| Particular | Description |
|---|---|
| Project Title | Smart Attendance Tracker |
| Student | Akansha Singh |
| Roll Number | 2601840009 |
| Course | B.Sc. (Hons.) Data Science |
| Semester | I |
| Section | A |
| University | K.R. Mangalam University |
| Programming Language | Python |

## Dataset Information

The project uses a synthetic dataset containing:

- **80 students**
- **5 subjects**
- **30 class days**

The subjects included are:

- DS101
- DS102 – Statistics
- DS103
- DS104
- DS105 – Communication Skills

Attendance information is stored using a dictionary of lists and can be loaded from and saved to CSV files.

## Technologies and Concepts Used

- **Python:** Main programming language.
- **Object-Oriented Programming:** Used to organise the project into classes.
- **Dictionaries and Lists:** Used to store attendance information.
- **CSV File Handling:** Used to read and save attendance records.
- **Custom Exception Handling:** Used to handle invalid roll numbers.
- **Data Analysis:** Used to calculate attendance percentages and identify patterns.
- **Data Visualisation:** Used to present attendance trends and comparisons.

## Main Classes

The project consists of three main classes:

1. **Student:** Represents student information.
2. **Course:** Represents subject-related information.
3. **AttendanceTracker:** Manages attendance records, calculations and analysis.

A custom exception named `InvalidRollNumberError` is also implemented to reject roll numbers outside the valid range.

## Key Findings

The analysis produced the following results:

| Analysis | Result |
|---|---:|
| Overall Average Attendance | 77.54% |
| Total Students | 80 |
| Students Below 75% | 29 |
| Defaulter Percentage | 36.2% |
| Best Attended Subject | DS105 |
| DS105 Average Attendance | 82.21% |
| Lowest Attended Subject | DS102 |
| DS102 Average Attendance | 71.46% |

### Subject-wise Defaulters

| Subject | Number of Defaulters |
|---|---:|
| DS101 | 21 |
| DS102 | 45 |
| DS103 | 41 |
| DS104 | 28 |
| DS105 | 21 |

### Day-wise Attendance

- Highest attendance: 83.25% on 08 October 2026.
- Lowest attendance: 63.75% on 25 September 2026.
- Attendance dips were observed on Mondays, Fridays, during the mid-term holiday week and towards the end of the term.

### Students with Lowest Attendance

- Sahil Singh – 48.67%
- Aman Verma – 57.33%
- Karan Bansal – 59.33%

## Recommendations

Based on the analysis, the following recommendations were identified:

- Send early warnings to students approaching the 75% attendance requirement.
- Give additional attention to DS102 Statistics because it has the lowest average attendance.
- Monitor Monday and Friday attendance more closely.
- Update and analyse attendance records every week instead of waiting until the end of the term.

## Project Outcomes

The project demonstrates how Python can be used to automate attendance management and reduce manual calculations.

It provides a systematic way to maintain student records, identify attendance defaulters and understand attendance patterns through data analysis.

It also provides practical experience in Object-Oriented Programming, file handling, exception handling and working with structured data.

## Limitations

- The dataset is synthetic and does not represent actual student attendance.
- The project is based on a fixed set of 80 students, 5 subjects and 30 class days.
- The attendance results are illustrative.
- The system may require modifications to support larger datasets or real-time attendance updates.

## Future Scope

- Add a graphical user interface for easier interaction.
- Introduce student-wise attendance reports.
- Add automatic notifications for attendance shortages.
- Support larger datasets and additional subjects.
- Explore database integration for improved record management.

## Conclusion

The Smart Attendance Tracker successfully demonstrates how Python programming can simplify attendance management through automation and data analysis.

By combining object-oriented programming, CSV file handling and custom exception handling, the project provides an organised approach to storing and analysing attendance records.

The project also highlights the importance of analysing attendance patterns to identify students who may need additional attention.

**Note:** All student records and attendance figures used in this project are synthetic and have been generated for academic demonstration purposes.

---

**Developed by:** Akansha Singh  
**B.Sc. (Hons.) Data Science | Semester I**  
**K.R. Mangalam University**
