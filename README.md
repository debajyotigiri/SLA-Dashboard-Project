# 📊 SLA & Operations Performance Dashboard (Excel, Power BI)

## 🧠 About This Project

In many operations teams, tracking SLA performance and identifying delays becomes difficult due to scattered data and manual reporting.  

I built this project to solve that problem by creating a **centralized and interactive dashboard** using Excel and Power BI. The goal was to bring all key operational metrics into one place and make performance tracking simple, visual, and actionable.

---

## 🎯 Objective

The main objective of this project is to:

- Monitor SLA compliance across operations
- Track pending workload and turnaround time (TAT)
- Identify process-level and team-level inefficiencies
- Enable faster and data-driven decision-making

---

## 🛠️ Tools & Technologies Used

- **Microsoft Excel** – Data cleaning and preparation  
- **Power BI** – Data modeling, DAX calculations, and dashboard creation  

---

## 📁 Dataset Details

The dataset simulates real operational data and includes:

- Case ID (unique identifier)
- Received Date & Closed Date
- SLA Days (expected resolution time)
- Status (Pending / Completed)
- Process Type (Claims, Verification, etc.)
- Assigned Team
- Priority (High, Medium, Low)

---

## ⚙️ Data Preparation

Before building the dashboard, I performed the following steps in Excel:

- Cleaned and standardized raw data
- Created **TAT (Turnaround Time)** using date difference
- Built **SLA Status** column (Breached / Within SLA)
- Ensured data consistency for analysis

---

## 📊 Key Metrics Created

Using Power BI (DAX), I developed the following KPIs:

- Total Cases  
- Pending Cases & Pending %  
- Average TAT  
- Breached Cases  
- SLA Breach %  
- SLA Target % and Variance  

These KPIs help in quickly understanding overall operational health.

---

## 📈 Dashboard Highlights

The dashboard includes:

- **SLA Status Distribution** (Donut Chart)  
- **Monthly Trend Analysis** (Cases & Breaches over time)  
- **Team Performance Comparison**  
- **Process-wise Case Distribution**  
- **Priority-wise Workload Analysis**  
- **SLA Target vs Actual Performance**  

Interactive slicers (Team & Date) allow dynamic filtering.

---

## 🔍 Key Findings & Recommendations
🔷 What I Observed
-SLA performance is low – Only ~57% compliance against a 90% target, which clearly shows a major gap.
-All teams are struggling equally – Breach rates are similar (around 42–45%), so the issue looks more systemic than team-specific.
-High workload impacts performance – Breaches increase during high-volume months, meaning capacity is not scaling properly.
-Pending cases are high (~15%) – This backlog is likely adding pressure and causing further delays.
-TAT is quite high (82+) – Even completed cases are taking longer than expected, pointing to process inefficiencies.

---

## 🔷 What I Recommend
-Set realistic short-term targets – Instead of directly aiming for 90%, move step-by-step (e.g., 70% first).
-Prepare for high-volume periods – Add a simple surge plan to handle peak workloads.
-Analyze delayed cases deeply – Each team should review a few breached cases to understand root causes.
-Focus on high-priority cases first – Ensure they are picked up quickly (within 24 hours).
-Reduce backlog gradually – Dedicate some daily effort to clear older pending cases.
-Improve process efficiency – Look into bottlenecks in key processes and try to reduce TAT.
-Use dashboard regularly – A quick daily review can help catch issues early.


## 📌 Final Thoughts

This project reflects my ability to combine **data analysis, business understanding, and visualization** to solve real-world operational problems.  

It can be further enhanced by integrating live data sources or adding predictive analytics, but even in its current form, it provides strong decision-making support.

---

## 🙌 Feedback

I’m always open to feedback and suggestions to improve this project.  
If you find this useful, feel free to connect or share your thoughts!
---

**Author:** Debajyoti Giri  
MBA (Business Analytics) | Operations & Data Enthusiast
