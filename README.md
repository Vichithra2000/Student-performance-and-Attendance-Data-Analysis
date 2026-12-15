# Student-performance-and-Attendance-Data-Analysis
## 1. Project Overview
This Data Analytics project report evaluates the key academic, behavioral, and support factors affecting student GPA across 1,530 student records. The raw data was cleaned and preprocessed using Microsoft Excel. An interactive Power BI dashboard built to analyze student performance (`GPA`) across attendance (`Absences`), weekly study hours (`StudyTimeWeekly`), parental support (`ParentalSupport`), GPA categories, and extra activities.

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

## 5. Power BI: Student Performance & Attendance Analytics Dashboard
### Key KPIs & Slicers
- **KPI Cards:** Total Students, Average GPA, Average Weekly Study Time, Average Absences
- **Interactive Slicers:** Age, Gender, Ethnicity, Tutoring

### Data Preparation & DAX Logic
- **Categorical Binning (`SWITCH`):** Created custom DAX calculated columns for **Absence Group** and **Study Time Group** to group continuous values into readable intervals.
- **Spatial Note:** Geographic location columns are not present in this dataset, so map visuals were not used.
### Custom DAX Calculated Columns

To group continuous numeric variables into meaningful intervals for visualization, the following calculated columns were created using the `SWITCH` function:

#### 1. Absence Group
Categorizes student absence counts into 5 distinct attendance intervals:
```dax
Absence Group = 
SWITCH(
    TRUE(),
    'train'[Absences] <= 5, "0-5 Days",
    'train'[Absences] <= 10, "6-10 Days",
    'train'[Absences] <= 15, "11-15 Days",
    'train'[Absences] <= 20, "16-20 Days",
    "21+ Days"
)
```

#### 2. Study Time Group
Segments weekly study hours into 4 progressive time brackets:
```dax
Study Time Group = 
SWITCH(
    TRUE(),
    'train'[StudyTimeWeekly] <= 5, "0-5 Hrs",
    'train'[StudyTimeWeekly] <= 10, "5-10 Hrs",
    'train'[StudyTimeWeekly] <= 15, "10-15 Hrs",
    "15+ Hrs"
)
```

### Visuals Included
1. **Average GPA by Absence Group** (Column/Bar Chart)
2. **Average GPA by Study Time Group** (Column/Bar Chart)
3. **Students by GPA Category** (Donut Chart)
4. **Average GPA by Parental Support Level** (Bar Chart)
5. **Impact of Extra Activities on GPA** (Extra activities / drill-down comparison)


## Dashboard Images 

![dashboard](Images/Dashboard_pic.png)
