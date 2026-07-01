# HR Analytics Dashboard

An interactive Power BI Dashboard designed to analyze employee attrition, job satisfaction, and demographic trends within an organization. This dashboard translates complex HR data into actionable insights for leadership.

## 📊 Project Overview
The dashboard focuses on understanding employee turnover (attrition) and identifying key factors contributing to employee satisfaction and retention.

### Key Metrics & Insights
- **Total Employee Count & Demographics**: Breakdown by age groups, gender, marital status, and education field.
- **Attrition Analysis**: Turnover rate by department, job role, distance from home, and tenure.
- **Job & Environment Satisfaction**: Core metrics evaluating work-life balance, environment satisfaction, and relationship satisfaction.
- **Compensation & Income**: Salary slabs, monthly income distributions, and overtime impact.

---

## 📁 Repository Structure
- **[HR_ANALYTICS_DASHBOARD.pbix](HR_ANALYTICS_DASHBOARD.pbix)**: The main Power BI Desktop dashboard file containing report pages and data models.
- **[HR_Analytics.csv](HR_Analytics.csv)**: The raw HR dataset used as the data source (1,482 employee records).
- **[.gitignore](.gitignore)**: Configuration file to exclude temporary Power BI and system files.

---

## 🛠️ How to View & Use the Dashboard

### Prerequisites
- **Power BI Desktop** (Free to download from the Microsoft Store or official website).

### Steps to Run Locally
1. **Clone the Repository**:
   ```bash
   git clone <your-repository-url>
   ```
2. **Open the Dashboard**:
   Double-click the `HR_ANALYTICS_DASHBOARD.pbix` file to open it in Power BI Desktop.
3. **Re-link the Data Source** (if needed):
   If Power BI shows a data load warning, you may need to update the CSV file path:
   - Go to the **Home** tab in Power BI.
   - Click on **Transform Data** > **Data source settings**.
   - Select the `HR_Analytics.csv` data source and click **Change Source**.
   - Browse and select the `HR_Analytics.csv` file from your local cloned directory.
   - Click **Close & Apply** to refresh the data model.

---

## 📈 Dataset Details
The dataset `HR_Analytics.csv` includes the following primary variables:
- **Demographics**: `Age`, `AgeGroup`, `Gender`, `MaritalStatus`, `EducationField`
- **Employment Details**: `Department`, `JobRole`, `JobLevel`, `EmployeeNumber`, `TotalWorkingYears`, `YearsAtCompany`, `YearsInCurrentRole`
- **Satisfaction**: `JobSatisfaction`, `EnvironmentSatisfaction`, `RelationshipSatisfaction`, `WorkLifeBalance`
- **Financials**: `MonthlyIncome`, `DailyRate`, `HourlyRate`, `PercentSalaryHike`
- **Key Target**: `Attrition` (Yes/No)
