🎓 Student Performance Dashboard
An interactive student performance analysis dashboard built with Microsoft Power BI. This project brings together student information, academic scores, attendance records, and behavior data to help explore student outcomes through interactive reports and visualizations.

The dashboard provides an overview of student performance across subjects, classes, and terms, along with a dedicated Student Profile page for reviewing an individual student's academic, attendance, and behavior details.
📌 Project Overview
This project demonstrates how Power BI can be used to organize educational data, create analytical measures, and present useful insights through interactive visualizations.

The dashboard focuses on the following areas:
- 👨‍🎓 Student count and student-level performance overview
- 📊 Average score comparison across subjects and classes
- 📈 Score percentage analysis across academic terms
- 🟠 Behavior count and behavior-type distribution
- 🗓️ Attendance percentage and attendance records
- 🔎 Individual student profile analysis
- 🎯 Performance category analysis
- 🎛️ Interactive filtering by class, section, subject, and term
The report is provided as a Power BI .pbix file and can be opened and explored using Microsoft Power BI Desktop.
📚 Dashboard Pages
The Power BI report contains three pages:
Page	Description
Page 1 – Overview	Main dashboard showing total students, attendance percentage, score percentage, average score by subject and class, score percentage by term, behavior distribution, and a student performance table.
Student Profile	Drill-through page for an individual student, with attendance and score KPIs plus detailed score, attendance, and behavior records.
Tooltip – Scores	Tooltip page showing average score per subject for additional context while exploring report visuals.


📊 Key Performance Indicators
The report includes the following KPI cards and measures:
KPI / Measure	Purpose
Total Students	Displays the total student count.
Attendance %	Shows the attendance percentage in the current report filter context.
% Score	Shows the score percentage in the current report filter context.
Average Score per Subject	Supports comparison of average scores across subjects.
Behavior Count per Type	Counts behavior records by behavior type.
Performance Category	Displays a student performance category in the student-level table.


The PBIX report references these measures, but the underlying DAX definitions are not included in this README. Their exact calculation logic should be reviewed in the Power BI model.
🔍 Features & Analysis
1. 👨‍🎓 Student Overview
The Overview page provides a summary of the student data through KPI cards and a student-level table.

The main student table includes:
- Student ID
- Student Name
- Score Percentage
- Performance Category
This allows users to review student-level outcomes alongside the overall dashboard indicators.
2. 📊 Subject and Class Performance Analysis
A clustered column chart compares Average Score per Subject, with student Class used to distinguish the series.

This visual helps users explore how average subject scores compare across classes.
3. 📈 Term-wise Score Analysis
A line chart displays Score Percentage (%) by Term.

This visual supports exploration of score patterns across the academic terms represented in the data.
4. 🟠 Behavior Analysis
A donut chart displays the Behavior Count per Type, grouped by BehaviorType.

This provides a visual summary of the behavior records by category.
5. 🎛️ Interactive Dashboard Filters
The Overview page includes slicers for:
- Class
- Section
- Subject
- Term
Use these slicers to filter the report and explore the visuals for a selected class, section, subject, or term. KPI values and chart results respond to the active filter context.
6. 🔎 Individual Student Profile
The Student Profile page is configured as a drill-through page using the student Name field.

The page provides:

Student summary
- Student name
- Attendance percentage
- Score percentage
Academic score details
- Subject
- Exam Type
- Term
- Score
- Max Score
Attendance details
- Date hierarchy information
- Attendance Status
- Attendance Reason
Behavior details
- Date hierarchy information
- Behavior Type
- Notes
Users can open a student's profile through the report's drill-through interaction and use the back button to return to the previous report page.
7. 💬 Score Tooltip
The report includes a dedicated tooltip page with a bar chart of Average Score per Subject. This provides additional subject-level context when interacting with supported report visuals.
🗂️ Data Model
The report uses the following tables:
Table	Fields / Role visible in the report
Students	StudentID, Name, Class, Section, and the Total Students measure.
Scores	Subject, ExamType, Term, Score, MaxScore, % Score, Average Score per Subject, and Performance Category.
Attendance	Date, Status, Reason, and Attendance %.
Behavior	Date, BehaviorType, Notes, and Behavior Count per Type.


The report uses these tables and measures to provide overview analysis and student-level drill-through details.

The exact data source, table relationships, relationship cardinalities, and DAX formulas are not documented here because they cannot be confirmed from the report visuals alone.
🛠️ Technologies Used
Technology	Purpose
Microsoft Power BI Desktop	Report development and interactive dashboard
Power Query	Data preparation and transformation, if configured in the model
Power BI Data Model	Organizing student, score, attendance, and behavior data
DAX	Measures used by the report, including score, attendance, and behavior metrics


📂 Project Structure
Student-Performance-Dashboard/
│
├── Student_Performance_Dashboard.pbix   # Power BI dashboard report
└── README.md                             # Project documentation
⚙️ Installation
1. Install Power BI Desktop
Download and install Microsoft Power BI Desktop:

https://www.microsoft.com/power-platform/products/power-bi/desktop
2. Download the Project
Clone the repository:
git clone <your-repository-url>
Or download the repository as a ZIP file and extract it to your computer.
3. Open the Power BI File
Locate the following file in the project folder:
Student_Performance_Dashboard.pbix
Open it using Microsoft Power BI Desktop.
▶️ How to Use the Dashboard
1. Open Student_Performance_Dashboard.pbix in Power BI Desktop.
2. Start with the Page 1 – Overview report page.
3. Review the Total Students, Attendance %, and % Score KPI cards.
4. Use the Class, Section, Subject, and Term slicers to filter the report.
5. Explore the subject-wise and class-wise average score chart.
6. Review the score percentage trend across terms.
7. Explore the behavior distribution chart.
8. Select a student record and use the drill-through option to open the Student Profile page.
9. Review the student's score, attendance, and behavior details.
10. Use the back button on the Student Profile page to return to the previous page.
📷 Dashboard Screenshots
Add screenshots of your actual Power BI report pages to this section before publishing the repository.

Suggested screenshot files:
- images/student-dashboard-overview.png — Overview page
- images/student-profile.png — Student Profile drill-through page
- images/score-tooltip.png — Scores tooltip
Once the screenshots are added to the repository, display them using:
![Student Performance Dashboard](images/student-dashboard-overview.png)

![Student Profile](images/student-profile.png)
📈 Expected Insights
By interacting with the report, users can explore:
- Overall student count and attendance percentage.
- Score percentage in the selected filter context.
- Average subject scores across different classes.
- Score percentage patterns across terms.
- Distribution of recorded behavior types.
- Individual student academic results.
- Individual student attendance status and reasons.
- Individual student behavior records and notes.
The insights available depend on the records loaded into the Power BI data model and the filters selected by the user.
📚 Concepts Demonstrated
This project demonstrates practical applications of:
- Business Intelligence (BI)
- Data visualization
- Power BI report development
- Data modeling
- DAX measures
- KPI reporting
- Interactive slicers and filtering
- Drill-through reporting
- Academic performance analysis
- Attendance analysis
- Student behavior analysis
- Multi-dimensional data exploration
⚠️ Data Privacy Note
Student information, academic scores, attendance records, and behavior notes may contain sensitive or personally identifiable information.

Before publishing this project or sharing screenshots publicly, make sure you have permission to share the data. Use anonymized or sample student records where appropriate, and do not expose confidential student information.
🚀 Future Improvements
Possible enhancements for this project include:
- Add year-wise and academic-session-wise performance analysis.
- Add more detailed attendance trend visualizations.
- Introduce configurable performance benchmarks.
- Add student risk indicators based on clearly defined criteria.
- Include additional filters, such as academic year or exam type, where the data supports them.
- Add documented DAX formulas and data definitions.
- Improve data validation and data-quality checks.
- Add comparison of student performance across multiple terms.
- Publish the report to Power BI Service with suitable access controls.
- Create a mobile-friendly report layout.
👨‍💻 Author
Prince Desai

Project: Student Performance Dashboard
Tool: Microsoft Power BI

A data visualization project focused on exploring student academic performance, attendance, and behavior through interactive business intelligence reporting.
⭐ If You Like This Project
If you found this project useful for learning Power BI, data visualization, data modeling, or educational data analysis, consider giving the repository a ⭐ on GitHub!
Built with Microsoft Power BI to make student performance data easier to explore and understand.

# Screenshot of project given below:

<img width="1366" height="768" alt="Screenshot (419)" src="https://github.com/user-attachments/assets/8256a1ef-621f-47b6-b497-5cccf614f152" />
<img width="1366" height="768" alt="Screenshot (420)" src="https://github.com/user-attachments/assets/d167b491-a9f0-4f9c-95ca-8036a28d8a3b" />
<img width="1366" height="768" alt="Screenshot (421)" src="https://github.com/user-attachments/assets/a0b5833d-6d4e-4f96-bbd2-b8d6723cf57b" />

