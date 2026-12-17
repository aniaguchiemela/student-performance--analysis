# Student Academic Performance and Influencing Factors

**Project:** Roar Nigeria Hub, Nsukka, Data Analytics Track (TECH4YOUTH)
**Author:** Chiemela Aniagu
**Date:** 17 December 2026

## 1. Problem Statement

Student grades are shaped by more than classroom effort, but schools often have limited time to identify which students are at risk. This project asks which background and school-related factors are associated with students' academic performance, whether those associations already appear in earlier grades, and where support could be targeted. The analysis is aimed at teachers and school staff who want to decide where early attention is most useful.

## 2. Objectives

1. Describe the distribution of final grades (G3) and the pass rate under a threshold of G3 ≥ 10.
2. Compare outcomes across sex, school, address, parental cohabitation, romantic relationship, and study time.
3. Test whether each observed gap was already present in the mid-year grade (G2) and whether zero final grades explain it.
4. Recommend support strategies that the evidence supports, and state the limits of what the data can show.

## 3. Data

The dataset is the Student Performance dataset from the UCI Machine Learning Repository (Cortez, 2008; https://doi.org/10.24432/C5TG7T; UCI dataset ID 320). This project uses the Mathematics file, `student-mat.csv`, which contains **395 students** and **33 variables**. The variables include demographic information (sex, age, address), family and social factors (parental cohabitation, family size, romantic relationship), school factors (school, study time, absences, failures), and three grades: G1 and G2 (earlier periods) and G3 (final grade). All grades are scored from 0 to 20.

The students attend two secondary schools in Portugal. The data does not represent Nigerian students, and findings here should not be generalized to Nigerian schools without local data.

## 4. Method

The analysis was carried out in Python (pandas, Matplotlib, Seaborn) in a Jupyter notebook, with the raw file kept separate from processed outputs.

**Loading and checking.** The file was loaded with the semicolon separator and checked for shape, missing values, duplicate rows, and stray quotation marks. None were found, so the cleaning step made no changes. A cleaned copy was saved to `data/processed/` so the pipeline is reproducible.

**Outcome measures.** Mean and median G3 were calculated, along with the pass rate, defined as the share of students with G3 ≥ 10. KMeans clustering was tried on study time and G3 as an exploratory step, but it mainly split students by grade and did not add information about study time, so it is not used as a finding.

**Group comparisons.** For each factor, the analysis reports the count, mean and median G3, and pass rate. It then checks three things: whether the gap is already present in G2, whether it survives when zero final grades are excluded, and how many zero final grades each group has.

**Zero final grades.** Thirty-eight students (9.6%) have G3 = 0. The data does not explain these zeros. This report treats them as students who did not complete the final assessment, which is an assumption and is labelled as such throughout.

## 5. Findings

**Overall performance.** The mean final grade is 10.42 and the median is 11. 265 of 395 students (67.1%) reach the pass threshold of G3 ≥ 10. The grade distribution has a main body between about 7 and 18, with its peak at 11 to 12.5, and a separate group of 38 students at zero (Figure: `histogram_g3.png`).

**Grades across periods.** The median is 11 in G1, G2, and G3, but the mean falls from 10.91 to 10.71 to 10.42, and the standard deviation rises from 3.32 to 3.76 to 4.58. The zeros explain this pattern: there are none in G1, 13 in G2, and 38 in G3. Every student with G2 = 0 also has G3 = 0, and 25 further students who scored above 0 in G2 scored 0 in G3 (Figure: `boxplot_grades_by_period.png`). Among students with non-zero G2 and G3, the correlation between the two grades is 0.97. Across all students it is 0.90, because the zero group weakens the relationship.

**Study time.** Median G3 rises from 10 at study-time level 1 to 12 at levels 3 and 4. Mean G3 is 10.05, 10.17, 11.40, and 11.26 across the four levels. The pattern is modest, and level 4 has only 27 students. The scatter plot shows that the colour split follows grade rather than study time (Figure: `scatter_studytime_g3.png`).

**Sex.** Male students average 10.91 and female students 9.97, a gap of 0.94 points. The pass rates are 71% and 64%. The gap is already present in G2 (11.07 vs. 10.39), and female students have a higher share of zeros (11.1% vs. 8.0%). Among students who stayed in the course, the gap is 0.66 points (Figure: `boxplot_g3_by_sex.png`). Zeros add to the gap but do not explain most of it.

**School.** GP students average 10.49 and MS students 9.85, a gap of 0.64 points. The pass rates are 68% and 63%. The gap is already present in G2 (10.78 vs. 10.20). Zero rates are similar (9.7% vs. 8.7%). Among students who stayed in the course, the gap is about 0.8 points. MS has only 46 students, so this finding is less stable than the others (Figure: `boxplot_g3_by_school.png`).

**Address.** Urban students average 10.67 and rural students 9.51, a gap of 1.16 points. The pass rates are 68% and 62%. The gap is almost entirely present in G2 (10.97 vs. 9.83). Zero rates are 9.1% for urban and 11.4% for rural students. Among students who stayed in the course, the gap is 1.02 points (Figure: `boxplot_g3_by_address.png`).

**Romantic relationship.** Students who report a romantic relationship average 9.58, and students who do not average 10.84, a gap of 1.26 points. The pass rates are 61% and 70%. Two things contribute: the zero rate is 15.2% among students with a relationship and 6.8% among those without, and G2 is also lower (10.12 vs. 11.01). Among students who stayed in the course, the gap shrinks to about 0.3 points (Figure: `boxplot_g3_by_romantic.png`). The largest gap in the dataset is therefore mostly a combination of earlier performance and zeros whose cause is unknown.

**Parental cohabitation.** Students whose parents live apart (41 students) average 11.20, and those whose parents live together (354 students) average 10.32, a gap of 0.88 points. Only 2 of the 41 students have a zero final grade, and among students who stayed in the course the gap is about 0.3 points. The group is small, so this is reported as a pattern to watch rather than a finding (Figure: `boxplot_g3_by_Pstatus.png`).

**Summary across factors.** Most gaps were already present in G2, which shows that they reflect performance earlier in the year. Zeros widen the gaps for sex, address, and romantic relationship, but they do not account for the school gap or the Pstatus pattern.

## 6. Limitations

- **Association, not cause.** The data is observational and cross-sectional. None of the relationships shows that a factor causes higher or lower grades.
- **Unknown meaning of zeros.** The dataset does not say why 38 students have G3 = 0. The report assumes non-completion, which may be wrong. If zeros mean something else, the conclusions about the zero group change.
- **Small groups.** MS (46 students) and Pstatus "apart" (41 students) produce less stable averages.
- **Earlier grades dominate.** G2 is closely related to G3, so background factors have limited room to explain what G2 has already captured.
- **Missing context.** The data has no information on study methods, teaching quality, family income, or reasons for absence or dropout.
- **Different context.** The schools are in Portugal, and the grading system is different from Nigeria's. Results cannot be transferred directly.

## 7. Support Strategies

The following recommendations follow from the evidence and do not assume causation:

1. **Use G2 as an early-warning signal.** Every student with G2 = 0 also had G3 = 0, and G2 correlates strongly with G3. Schools could check students with low mid-year grades early in the term.
2. **Check in with students in groups that start behind.** Rural students and students who report a romantic relationship had lower G2 averages. Schools could offer confidential check-ins for these groups, without treating the group membership itself as a problem.
3. **Monitor students who fall to zero between G2 and G3.** Twenty-five students dropped from above zero to zero. Follow-up contact in the second half of the year could identify those at risk of not completing.
4. **Collect more data before acting on smaller groups.** For MS students and students whose parents live apart, schools should gather more records before making decisions.

## 8. References

- Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
- Cortez, P., & Silva, A. (2008). Using data mining to predict secondary school student performance. *Proceedings of the 5th Annual Future Business Technology Conference*.
