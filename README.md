# Student-performance-and-Attendance-Data-Analysis
## 1. Project Overview
This Data Analytics project report evaluates the key academic, behavioral, and support factors affecting student GPA across 1,530 student records. The raw data was cleaned and preprocessed using Microsoft Excel.
## 2. Dataset Information
**Records:** 1,530 student records (train.xlsx-renamed to students_data)

**Key Features:** StudentID, Age, Gender, Ethnicity, ParentalEducation, StudyTimeWeekly, Absences, Tutoring, ParentalSupport, Extracurricular, Sports, Music, Volunteering, GPA

**Source:** https://www.kaggle.com/datasets/alisaamiella/students-performance-dataset?select=train.csv
## 3. Data Cleaning & Preparation (Excel)
**Categorical Encoding:** Converted binary numeric indicators (0 / 1) into clear labels (Female / Male for Gender; No / Yes for activity and support columns) for easier filtering and visualization.

**Missing Values:** Handled missing entries in ParentalEducation (142) and ParentalSupport (132) using "Unknown" so missing records remain transparent.

**Calculated Columns:**
  * **GPA Category:** High (>= 3.5), Average (2.5 – < 3.5), Needs Improvement (< 2.5)
  * **Attendance Level:** Low Absence (0–5), Moderate Absence (6–15), High Absence (16+)
    
**Identifier Formatting:** Set StudentID to Text so IDs are treated as identifiers rather than summed numerically.

## 4. Tools Used
* Microsoft Excel (Data Cleaning, Formulas, Paste Values, Sorting)
* Power BI (Data Modeling, Visualizations, Interactive Filtering)

## Dashboard Images 

![dashboard](Images/Dashboard_pic.png)
