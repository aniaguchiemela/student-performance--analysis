# Student Academic Performance and Influencing Factors

Analysis of final grades (G3) and background factors for 395 Portuguese secondary school students, using the UCI Student Performance dataset (Cortez, 2008).

## Problem
Which background and school factors are associated with student performance, whether those gaps already appear in mid-year grades, and where early support could be targeted.

## Dataset
- Source: UCI Machine Learning Repository, dataset ID 320. https://doi.org/10.24432/C5TG7T
- File used: `student-mat.csv` (Mathematics, 395 students, 33 variables)
- Licence: [state the licence from the UCI page]
- Context: Portuguese schools. Not representative of Nigerian students.

## Project structure
Student_Performance/
├── data/
│ ├── raw/ # original file, unchanged
│ └── processed/ # CleanedData.csv
├── notebooks/ # 01_student_performance_analysis.ipynb
├── visualizations/ # charts used in the report
└── reports/ # 01_student_performance_report.md

## How to run
1. Download `student-mat.csv` from the UCI link above and place it in `data/raw/`.
2. Install dependencies: `pip install pandas matplotlib seaborn scikit-learn`
3. Open `notebooks/01_student_performance_analysis.ipynb` and choose **Restart and Run All**.

## Key findings
- Mean final grade 10.42; 67.1% of students reach G3 ≥ 10.
- 38 students (9.6%) have G3 = 0. Their meaning is not stated in the data; the analysis assumes non-completion.
- Most gaps by sex, school, address, and romantic relationship were already present in G2.
- Zero final grades widen the sex, address, and romantic gaps, but do not explain the school gap.
- Correlation between G2 and G3 is 0.97 for students who stayed in the course.

## Limitations
Observational data, so results show association, not cause. Small groups (MS, parents living apart) give unstable averages. See the report for full limitations.

## Report
See `reports/01_student_performance_report.md`.

## Author
Aniagu Chiemela Camilius, Roar Nigeria Hub, Nsukka, TECH4YOUTH Data Analytics Track