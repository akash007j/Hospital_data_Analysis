# Hospital Data Analysis Dashboard

**Power BI | Healthcare Analytics | Data Visualization | Interactive Reporting**

A hospital analytics report developed in Microsoft Power BI. The report brings together hospital overview, patient, doctor, hospital operations, and KPI-focused pages to help explore key healthcare and operational information.

---

## Project Overview

This project presents hospital-related information through an interactive Power BI report. It is organized into dedicated report pages so users can explore different areas of hospital operations, including:

- Overall hospital overview
- Patient details and patient-related metrics
- Doctor information and commission-related metrics
- Hospital beds, rooms, tests, and surgery-related information
- Key operational indicators such as discharges and medical stock

The report includes cards, charts, tables, slicers, and page navigation to support interactive exploration.

## Report Pages

### 1. Home Page

A landing page for the report. It includes hospital-themed images and page navigation to move between report sections.

### 2. Overview

The Overview page provides a high-level view of hospital activity. The visuals and fields in this page cover:

- Patient and doctor counts
- Discharged patients and discharge percentage
- Staff count
- Patient feedback and feedback stars
- Occupied beds and available beds
- Medical stock sold and remaining stock
- Hospital bills by charge type
- Stock quantity by day and month
- Stock trend over time
- Admitted patient count

### 3. Patient

The Patient page provides patient-level information and related analysis, including:

- Patient ID, name, age, gender, blood group, address, state, and phone
- Patient status and department
- Assigned doctor
- Admission date and discharge date
- Diagnosis and room type
- Medicine quantity
- Medical stock category and quantity
- Hospital bill charge type and amount

The page also includes slicers and summary cards to help explore patient information.

### 4. Doctor

The Doctor page focuses on doctor details and doctor-related financial information, including:

- Doctor name, department, qualification, experience, and salary
- Patient feedback
- Fee charges and paid amount
- Commission and commission amount
- Estimated commission-related values
- Appointment date/time

The page includes doctor and commission slicers, cards, a gauge, and a detailed table.

### 5. Hospital

The Hospital page contains operational views related to:

- Room types and bed status
- Doctor and appointment information
- Patient tests, test names, notes, and status
- Surgery appointment dates
- Patient age categories

### 6. KPIs

The KPI page highlights selected operational indicators, including:

- Remaining medical stock
- Discharged patients
- Total beds
- Appointment-related patient information
- Stock sold
- Stock left

A bed-status slicer is also included.

## Power BI Features Used

- **Cards** — display key metrics and summary values.
- **Bar and column charts** — compare categories and operational measures.
- **Donut charts** — show proportional information, such as stock and bed status.
- **Line charts** — display trends over time.
- **Tables** — present detailed patient and operational records.
- **Slicers** — filter report information interactively.
- **Gauge visual** — display commission-related information.
- **Page navigation** — move between report pages.
- **Custom visual** — the report package includes a histogram custom visual.

## Data Fields and Subject Areas

The report references data entities and fields associated with the following subject areas:

| Subject area | Examples of fields shown in the report |
|---|---|
| Patient | Patient ID, name, age, gender, blood group, address, status |
| Doctor | Name, department, qualification, experience, salary |
| Appointment | Date and time |
| Hospital bills | Charge type and amount |
| Rooms and beds | Room type, bed status, total beds |
| Medical stock | Category, quantity, stock sold, remaining stock |
| Medicine usage | Medicine quantity |
| Patient tests | Test name, notes, status |
| Surgery | Appointment date |
| Feedback | Feedback and feedback stars |
| Date table | Date, day, month name |


## Dashboard Screenshots

Add screenshots of the report pages here when ready. Create an `images` folder in the repository and place your screenshot files inside it.

### Home Page

![Hospital Dashboard - Home Page](images/home-page.png)

### Overview Page

![Hospital Dashboard - Overview](images/overview.png)

### Patient Page

![Hospital Dashboard - Patient](images/patient.png)

### Doctor Page

![Hospital Dashboard - Doctor](images/doctor.png)

### Hospital Page

![Hospital Dashboard - Hospital](images/hospital.png)

### KPI Page

![Hospital Dashboard - KPIs](images/kpis.png)

## Repository Structure

```text
Hospital-Data-Analysis/
│
├── Hoapital_mini_project.pbix
├── README.md
│
└── images/
    ├── home-page.png
    ├── overview.png
    ├── patient.png
    ├── doctor.png
    ├── hospital.png
    └── kpis.png
```


## How to Explore the Project

1. Clone or download this repository.
2. Open `Hoapital_mini_project.pbix` using Microsoft Power BI Desktop.
3. Use the page navigation to move between the report sections.
4. Explore the cards, charts, tables, and slicers on each page.
5. Select slicer values to filter the report and examine the available information.

## Project Outcome

This project demonstrates the use of Power BI to organize hospital-related information into an interactive report. It showcases report-page design, KPI presentation, data visualization, slicer-based filtering, and navigation across multiple report sections.

## Tools and Skills

- Microsoft Power BI
- Power Query / data preparation
- Data modeling
- DAX measures
- KPI reporting
- Interactive dashboards
- Data visualization


## Author

**Akash Jagdale**  
Data Analyst

**Skills:** SQL | Advanced Excel | Power BI | Python
