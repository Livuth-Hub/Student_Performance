# Student Performance Analysis — Portfolio Project Pitch

## 1. Topic & Dataset
- **Topic:** Identifying academic, attendance, and study-habit factors that drive student performance.
- **Dataset:** Public Kaggle / CSV Student Performance dataset (e.g., *Student Performance Factors* or *Students Performance in Exams* — replace with your exact dataset title, source URL, and license/date).
- **Scope:** Exploratory data analysis (EDA) and baseline predictive modeling to flag at-risk students early.

## 2. Three Measurable Analytical Questions
1. **Attendance Impact:** How strongly does attendance rate correlate with final exam score (measured by Pearson/Spearman $r$ and difference in mean scores between $<80\%$ and $\ge 80\%$ attendance cohorts)?
2. **Study Time vs. Outcomes:** After controlling for prior grades, how much variance in final score is explained by weekly study hours and homework completion (measured by $R^2$ and MAE in a regression model)?
3. **At-Risk Classification:** Which combination of early-term features best predicts failing/low-performing students before finals (measured by ROC-AUC, precision, and recall)?

## 3. Data Dictionary (5 Key Columns)
| Column Name | Data Type | Description | Notes / Quality Check |
| :--- | :--- | :--- | :--- |
| `student_id` | string / int | Unique identifier per student record | Check for duplicates or missing IDs |
| `attendance_rate` | float | Percentage of classes attended (0–100) | Verify bounds and missing values |
| `study_hours_per_week` | float | Self-reported or logged weekly study hours | Watch for outliers / zeros |
| `previous_score` | float | Prior term or midterm grade | Confirm scale (e.g., 0–100 vs. GPA) |
| `final_score` | float / int | Target outcome metric (final exam/grade) | Primary target for Q1–Q3 |

## 4. Planned Approach & Deliverables
- **Data Cleaning:** Standardize column names, handle missing values/duplicates, and document encoding rules.
- **Analysis & Visuals:** Distribution plots, correlation heatmap, and cohort comparisons.
- **Next Milestone:** Commit the raw/linked dataset notes (or script to fetch it), EDA notebook, and final summary metrics to this repository.
