<div align="center">

# 🎓 StudentPulse — Student Performance Dashboard
### *A 2-Page Interactive Power BI Report for Academic, Attendance & Behavior Analysis*

[![Power BI](https://img.shields.io/badge/Microsoft-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Pages](https://img.shields.io/badge/Report%20Pages-2-2E7D32?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![Model](https://img.shields.io/badge/Model-Star%20Schema%20(4%20Tables)-7B1FA2?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measure%20Table-FF6F00?style=for-the-badge&logo=powerbi&logoColor=white)](https://learn.microsoft.com/dax/)
[![Records](https://img.shields.io/badge/Students-1K-1565C0?style=for-the-badge&logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/)

<br/>

> *"Data that helps every student grow."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🗂️ Data Model](#️-data-model)
- [🔄 Dashboard Workflow](#-dashboard-workflow)
- [🧾 Page-by-Page Explanation](#-page-by-page-explanation)
- [🖥️ Dashboard Screenshots](#️-dashboard-screenshots)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [⚠️ Known Issues](#️-known-issues)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

**StudentPulse — Student Performance Dashboard** is a Power BI project that turns a **1,000-student school dataset** into an interactive performance report. It answers the questions a teacher or school head asks every term: *How is the school performing? Which subjects are weak? How regular is attendance? How do students behave? And how is one particular student doing?*

The report has **two pages**:

- **Student Overview** — total students, average attendance, average score, subject-wise and term-wise scores, behavior distribution and a student-wise performance table
- **Student Profile** — a drill-through page that opens the full picture of **one selected student**: score %, attendance %, performance category, behavior count, subject scores and behavior types

> 📅 **Period covered:** 16 Jun 2024 – 16 Jun 2025 (attendance & behavior records)  ·  🏫 **Classes:** 1 – 12  ·  📚 **Subjects:** 5  ·  📝 **Terms:** 3

This project is designed to:
- Track **total students, average score and attendance** for the whole school
- Compare **subject-wise and term-wise** academic performance
- Group students into **High / Medium / Low** performance categories
- Understand **behavior patterns** — positive (Helpful, Participative) and negative (Late, Disruptive, Absent without notice)
- Open a **single-student profile** with one click using drill-through
- Let users **slice the Overview page** by Class, Section, Subject and Term

---

## 🎯 Problem Statement

> **Objective:** Build a Power BI dashboard that gives teachers and school management an instant, filterable view of student academics, attendance and behavior — school-wide and for each individual student — without opening the raw data.

| 📂 Category | 🧩 Page | 🔍 Description |
|-------------|---------|----------------|
| School Performance | Student Overview | Total students, average score, subject and term comparison, performance category of every student |
| Attendance | Student Overview / Profile | School-wide and student-wise attendance percentage |
| Behavior | Student Overview / Profile | Distribution of the 5 behavior types |
| Individual Student | Student Profile | Score %, attendance %, category, behavior and subject scores for one student |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📑 **2 Report Pages** | A school-level Overview and a student-level Profile |
| 🧭 **Sidebar Menu** | Left-side menu with icons; the current page is highlighted in purple |
| 🔢 **7 KPI Cards** | 3 on the Overview (**1K** students, **90.0%** attendance, **49.9** avg score) and 4 on the Profile (score %, attendance %, category, behavior count) |
| 🎛️ **Dropdown Slicers** | Class, Section, Subject and Term on the Overview page |
| 🔍 **Drill-through** | Right-click a student → *Drill through* → **Student Profile** (filtered on `StudentID`), with a back button to return |
| 🔖 **Bookmarks** | *Academic View* and *Behavior View* buttons on the Overview page switch which visuals are shown |
| 📊 **Varied Charts** | Bar, line and donut charts plus a table with colour-scale formatting on score % |
| 🏷️ **Performance Category** | A custom DAX measure that tags each student as High, Medium or Low |
| 💡 **Key Insights Panel** | Short written insights beside the student table |
| 🎨 **Branded Theme** | Dark navy and purple theme, StudentPulse logo and the quote *"Education is the key to success. keep learning, keep growing!"* |

---

## 🏗️ Project Structure

```
📦 student-performance-dashboard/
│
├── 📄 student_performance_dashboard.pbix  ← Main Power BI report (entry point)
│
├── 🖼️ images/
│   ├── page1_student_overview.png         ← Screenshot – Page 1
│   └── page2_student_profile.png          ← Screenshot – Page 2
│
└── 📄 README.md                           ← Project documentation
```

**Pages inside `student_performance_dashboard.pbix`:**

```
📄 Page 1 : Student Overview    ← KPIs, subject/term scores, behavior donut, student-wise table, insights
📄 Page 2 : Student Profile     ← Drill-through page: one student's score, attendance, category, behavior
```

---

## 🗂️ Data Model

The report uses a **star schema** — 1 dimension table (`Students`), 3 fact tables, and a separate **Measure Table** (`_Measures`) that holds all DAX measures. Every fact table connects to `Students` through `StudentID` (**many-to-one**, single direction).

```
                       ┌──────────────┐
                       │   Students   │
                       │  (StudentID) │
                       └──────┬───────┘
                 ┌────────────┼────────────┐
                 │ 1          │ 1          │ 1
                 ▼ *          ▼ *          ▼ *
          ┌────────────┐ ┌────────────┐ ┌────────────┐
          │   Scores   │ │ Attendance │ │  Behavior  │
          └────────────┘ └────────────┘ └────────────┘

                 ┌─────────────────────────┐
                 │   📐 _Measures          │  ← All KPI / DAX measures
                 └─────────────────────────┘
```

| Table | Type | Rows | Key Fields Used |
|-------|------|------|-----------------|
| `Students` | Dimension | 1,000 | `StudentID`, `Name`, `Gender`, `Class`, `Section` |
| `Scores` | Fact | 30,000 | `StudentID`, `Subject`, `ExamType`, `Score`, `MaxScore`, `% Score`, `Term` |
| `Attendance` | Fact | 100,000 | `StudentID`, `Date`, `Status` (Present / Absent), `Reason` |
| `Behavior` | Fact | 6,500 | `StudentID`, `Date`, `BehaviorType`, `Notes`, `Behavior Nature` (Positive / Negative) |
| `_Measures` | Measure table | — | Holds the 10 DAX measures (no data) |

**Main DAX measures in `_Measures`:**

| Area | Measure | Logic |
|------|---------|-------|
| 👥 Students | `Total Students` | `DISTINCTCOUNT(Students[StudentID])` |
| 📝 Academics | `Avg Score` | `AVERAGE(Scores[Score])` |
| 📝 Academics | `Avg % Score` | `DIVIDE(SUM(Scores[Score]), SUM(Scores[MaxScore]))` |
| 📝 Academics | `Best % Score` | `MAX(Scores[% Score])` |
| 🏷️ Category | `Performance Category` | `SWITCH` on `Avg % Score` → **High** ≥ 55%, **Medium** ≥ 45%, else **Low** |
| 📅 Attendance | `Attendance %` | Present records ÷ all attendance records |
| 📅 Attendance | `Absent Days` | Count of records where `Status = "Absent"` |
| 🧠 Behavior | `Behavior Count` | `COUNTROWS(Behavior)` |
| 🧠 Behavior | `Positive Behavior Count` | Behavior rows where `Behavior Nature = "Positive"` |
| 🧠 Behavior | `Negative Behavior Count` | Behavior rows where `Behavior Nature = "Negative"` |

> `Behavior Nature` is a derived column: **Helpful** and **Participative** are *Positive*; **Late**, **Disruptive** and **Absent without notice** are *Negative*.

---

## 🔄 Dashboard Workflow

```
Load CSV Data (Students, Scores, Attendance, Behavior)
      │
      ▼
┌──────────────────────────────┐
│   Power Query                │  ← Set data types, promote headers, replace blank Reason with "Not Specified"
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Star Schema Data Model     │  ← 1 Dim + 3 Fact tables + StudentID relationships
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   DAX Measure Table          │  ← Avg score, attendance %, behavior counts, performance category
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Slicers & Bookmarks        │  ← Class, Section, Subject, Term + Academic / Behavior view
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│   Student Overview           │  ← School-level view
└─────────────┬────────────────┘
              │  Drill through on StudentID
              ▼
┌──────────────────────────────┐
│   Student Profile            │  ← One-student view
└─────────────┬────────────────┘
              │
              ▼
     Student Insights Ready ✅
```

---

## 🧾 Page-by-Page Explanation

### 🏠 Page 1 — `Student Overview`

**Slicers:** Class · Section · Subject · Term  \
**Bookmark buttons:** Academic View · Behavior View

#### 🔢 KPI Cards

| Card | Value | Meaning |
|------|-------|---------|
| **Total Students** | 1K | Distinct students in the dataset |
| **Average Attendance** | 90.0% | Share of attendance records marked *Present* |
| **Average Score** | 49.9 | Mean score across all subjects and exams |

#### 📊 Visuals

| Visual | Type | Fields | Insight |
|--------|------|--------|---------|
| **Average Scores by Subject and Class** | Bar Chart | `Subject`, `Avg Score` | Math is highest (50.8) and Geography is lowest (49.2) |
| **Performance Trend by Term** | Line Chart | `Term`, `Avg Score` | Term 3 (50.3) is higher than Term 1 (49.7) and Term 2 (49.6) |
| **Behavior Types Distribution** | Donut Chart | `BehaviorType`, `Behavior Count` | The five behavior types are almost equal in size (about 20% each) |
| **Student-wise Academic Performance** | Table | `StudentID`, `Name`, `Class`, `Section`, `Avg % Score`, `Performance Category` | Colour-scaled score % with a High / Medium / Low tag for every student |
| **Key Insights** | Text box | — | Short written summary of the dataset |

---

### 👤 Page 2 — `Student Profile` *(drill-through page)*

**How to open:** On the Overview table, right-click a student → **Drill through → Student profile**. Use the **back arrow** (top-left) to return.

#### 🔢 KPI Cards

| Card | Example (S0001) | Meaning |
|------|-----------------|---------|
| **Avg % Score** | 51.4% | Student's total score ÷ total maximum score |
| **Attendance %** | 96.0% | Student's present days ÷ all recorded days |
| **Performance Category** | Medium | High / Medium / Low tag |
| **Behavior Count** | 5 | Behavior entries recorded for the student |

#### 📊 Visuals

| Visual | Type | Fields | Insight |
|--------|------|--------|---------|
| **Average Scores by Subject** | Bar Chart | `Subject`, `Avg Score` | Shows the strongest and weakest subject (History 61.5 vs Math 32.6 for S0001) |
| **Student-wise Academic Performance** | Table | `Subject`, `ExamType`, `Term`, `Score`, `% Score` | Exam-by-exam score detail for the student |
| **Behavior Types** | Donut Chart | `BehaviorType`, `Behavior Count` | Behavior mix of the student (e.g. 2 × Absent without notice, 1 × Helpful, 1 × Late, 1 × Participative) |

---

## 🖥️ Dashboard Screenshots

<div align="center">

### 🏠 Page 1 — Student Overview
<img width="1326" height="738" alt="page 1" src="https://github.com/user-attachments/assets/ea1ab0f6-a373-41fd-9907-254e8c0ffeb6" />


*KPI cards, subject and term scores, behavior distribution, student-wise table and key insights*

<br/>

### 👤 Page 2 — Student Profile
<img width="1325" height="742" alt="page 2" src="https://github.com/user-attachments/assets/3553437a-3272-472e-9f23-256523378171" />

*Single-student KPIs, subject scores, exam-wise score table and behavior types*

</div>

```
Sample Output — Average Score by Subject (Overview)
+------------+-----------+
| Subject    | Avg Score |
+------------+-----------+
| Math       |   50.8    |
| Science    |   50.0    |
| English    |   49.8    |
| History    |   49.5    |
| Geography  |   49.2    |
+------------+-----------+

Sample Output — Performance Trend by Term
+--------+-----------+
| Term   | Avg Score |
+--------+-----------+
| Term 1 |   49.7    |
| Term 2 |   49.6    |
| Term 3 |   50.3    |
+--------+-----------+
```

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 📊 **Microsoft Power BI Desktop** | Latest | Building the 2-page report |
| 🔧 **Power Query** | Built-in | Loading CSV files, setting data types and cleaning values |
| 🗂️ **Star Schema Modelling** | Built-in | 1 dimension + 3 fact tables with `StudentID` relationships |
| 📐 **DAX** | Built-in | KPI measures, attendance %, behavior counts and the Performance Category |
| 🔍 **Drill-through & Bookmarks** | Built-in | Student Profile page and Academic / Behavior view switch |
| 🎛️ **Visuals** | Built-in | Card, Slicer, Bar, Line, Donut, Table |
| 🎨 **Custom Theme & Icons** | — | Navy-purple theme, PNG icons and the StudentPulse logo |

---

## 📈 Results & Insights

After opening the dashboard, the following insights are visible:

- 👥 **Students** — **1,000** students across **Classes 1 to 12** (Sections A, B and C), **525** male and **475** female
- 📝 **Scores** — The average score is **49.9** and the data holds **30,000** score records across **5 subjects**, **3 exam types** (Unit Test, Mid Term, Final Exam) and **3 terms**
- 📚 **Subjects** — **Math (50.8)** scores the highest and **Geography (49.2)** the lowest, but all five subjects are within about 1.6 points of each other
- 📆 **Terms** — **Term 3 (50.3)** is the best term; Term 1 (49.7) and Term 2 (49.6) are almost the same
- 📅 **Attendance** — **90.0%** of the 100,000 attendance records are *Present*, which means about **9,950** absent records
- 🧠 **Behavior** — **6,500** behavior records fall into 5 types, each close to 20% of the total, so no single behavior dominates
- 🏷️ **Categories** — Students are tagged **High** (avg % score ≥ 55%), **Medium** (≥ 45%) or **Low** (below 45%)
- 👤 **Student Profile** — Any student can be opened with one click, for example **S0001 (Lara Simmons, Class 10-A)** has **51.4%** score, **96.0%** attendance and a **Medium** category

---

## ⚠️ Known Issues

| Issue | Detail |
|-------|--------|
| 📥 **Power BI Desktop needed** | The `.pbix` file opens only in Power BI Desktop (Windows) |
| 🧪 **Practice dataset** | The data is a sample school dataset made for learning — it does **not** belong to any real school or student |
| 📂 **Local file paths** | The four CSV files are loaded from a folder on the author's computer (`...\Student performance dashboard\dataset\`), so *Refresh* fails on another machine until the source path is changed in Power Query |
| ➕ **Summed % Score** | On the Student Profile table, *Sum of Score* and *Sum of % Score* are used (e.g. 0.50, 2.21), so the percentage column is not meaningful — it should show the individual `% Score` value |
| 📉 **Term order on trend line** | *Performance Trend by Term* is sorted by value (Term 3 → Term 1 → Term 2) instead of Term 1 → 2 → 3, and the Y-axis starts near 49.6, which makes a 0.7-point change look large |
| 🍩 **Cluttered donut labels** | On the Overview donut, labels such as *0.0K (0.74%)* and *1K (19.17%)* are hard to read; the centre of the donut also shows the average score (49.9), which is not related to behavior |
| 💡 **Static insight text** | The Key Insights are typed text boxes, so they do **not** update when slicers change, and they describe the dataset rather than give findings |
| 🔤 **Page name style** | The second page is named *"Student profile"* (small *p*) while the menu uses *"Student Profile"* |
| 🔍 **Rounded KPIs** | The *Total Students* card shows **1K**; the exact count (1,000) is visible only in the table |

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🧩 **Complete Student View** | Covers scores, attendance and behavior in one report |
| 🗂️ **Proper Data Model** | Star schema with a dedicated Measure Table — clean and easy to extend |
| 🔍 **Drill-through Profile** | One click from any student row to that student's full profile |
| 🎛️ **Fully Interactive** | Class, Section, Subject and Term slicers update every Overview visual instantly |
| 🏷️ **Easy Categories** | High / Medium / Low tags help teachers spot students who need support |
| 🎨 **Professional Design** | Consistent navy-purple theme, icons, sidebar menu and insights panel |
| 🧪 **Extensible** | Easy to add a Date table, gender analysis, class-wise comparison or a live school-system data source |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

> ℹ️ *The StudentPulse name and logo are used only for a learning/portfolio project.*

---

## 👤 Author

<div align="center">

### Priya Vadsak

[![GitHub](https://img.shields.io/badge/GitHub-23se02ml213--design-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/23se02ml213-design)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priya-vadsak-4347294300/)

> *"Behind every score is a student — a good dashboard never forgets that."*

**🎓 Role:** Power BI Learner \
**📍 Location:** India \
**🛠️ Skills:** Power BI, DAX, Data Modelling, Data Analysis, Python

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📚 [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference for visuals and reports
- 📐 [DAX Guide](https://dax.guide/) — Reference for DAX functions
- 🧠 [GeeksForGeeks](https://www.geeksforgeeks.org/) — Concept explanations
- 🔍 [W3Schools](https://www.w3schools.com/) — Beginner reference
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

*Made with ❤️ and ☕ — Last updated: December 2026*

</div>
