# PLP Data Analytics Assignment 4
## Student Performance EDA and Duka Electronics Board Report

**Student:** Alex Kinyua Kariuki  
**Programme:** PLP Academy – 1 Million Devs  
**Project:** Student Performance EDA and Duka Electronics Board Report

---

## 1. Project Overview

This project contains two data analytics engagements:

1. **Student Performance Analysis:** Exploratory data analysis of 1,200 student records to investigate academic performance, attendance, study hours, school type, gender, and county-level patterns.
2. **Duka Electronics Sales Analysis:** Analysis of 1,000 sales transactions to identify revenue trends, leading branches, product performance, and sales channel contributions.

The project uses Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, and Looker Studio.

## 2. Project Structure

```text
plp-da-a4-student-eda-and-board-report/
├── README.md
├── generate_data.py
├── requirements.txt
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
├── figures/
└── reports/
    └── duka_board_report.png
```

## 3. Environment Setup and How to Run

Clone the repository:

```bash
git clone https://github.com/Alkhan-019/plp-da-a4-student-eda-and-board-report.git
cd plp-da-a4-student-eda-and-board-report
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Generate the datasets:

```bash
python generate_data.py
```

Open the notebooks:

```bash
jupyter notebook
```

Run `student_eda.ipynb` for student performance analysis and `board_report.ipynb` for the Duka Electronics board report.

## 4. Five Key Student Performance Insights

1. **Overall academic performance:** Mean scores were approximately 71.89 in Mathematics, 74.52 in English, and 69.61 in Science.
2. **School-type difference:** Private-school students recorded an average score of 76.01 compared with 70.46 for public-school students, a difference of approximately 5.55 points.
3. **Study hours and performance:** The linear trend showed an estimated 2.12-point increase in average score for each additional study hour, with an R-squared of 0.495.
4. **Attendance and performance:** Students with higher attendance generally recorded higher average scores across the attendance groups.
5. **County-level variation:** Kisumu recorded the highest county average score at approximately 73.07, while Turkana recorded the lowest at approximately 70.97.

## 5. Duka Electronics Board Report

![Duka Electronics Board Report](reports/duka_board_report.png)

### Board Summary

Duka Electronics generated KSh 71,792,500 in revenue from 1,000 transactions between January and June 2026. Laptop sales contributed the largest share, generating KSh 41,535,000, followed by tablets at KSh 19,348,000. Nairobi was the leading branch, contributing KSh 26,106,100. In-store purchases generated the highest channel revenue at KSh 40,969,200. April was the strongest month, recording KSh 13,518,300, while the median transaction value was KSh 45,000. Management should prioritize inventory availability for laptops and tablets, examine the practices supporting Nairobi's performance, and investigate the factors behind April's stronger sales. The business should also assess opportunities to improve online and phone-order performance. These findings are based on a synthetic six-month dataset and describe revenue rather than profitability. Further analysis incorporating costs, stock availability, customer demographics, and longer historical periods would support more informed strategic decisions.

## 6. Interactive Dashboard

Explore the Looker Studio dashboard:

[Open Duka Electronics Board Dashboard](https://datastudio.google.com/reporting/c5d9529a-0481-4ccb-bf21-24006e28edd7)

See `dashboard.md` for dashboard details and screenshots.

## 7. Limitations

- The datasets are synthetically generated for learning purposes.
- The student analysis is observational and does not establish causation.
- The Duka analysis covers only six months.
- Profit margins, operating costs, inventory levels, and customer demographics were not provided.

## 8. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Looker Studio
- Git and GitHub
