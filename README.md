**Recruitment & Diversity Funnel Tracker**




An end-to-end HR & People Analytics project that models a realistic hiring pipeline across 6 departments and 4 role levels. It combines synthetic data generation in Python, relational database modeling and window-function analytics in SQLite, and interactive executive dashboards in Looker Studio.

Project Overview
Organizations frequently struggle with hidden bottlenecks in their hiring process, inefficient sourcing channels, and representation drop-offs at senior levels. This project simulates a full recruitment lifecycle—120 requisitions, 1,520 candidates, and 4,719 stage-level events—to uncover actionable insights around funnel conversion, stage velocity, source effectiveness, and diversity parity.

Key Headline Metrics
* Total Applicants: 1,520
* Total Hires: 116
* Overall Hire Rate: 7.63%
* Average Time-to-Fill: 40.44 Days
* Offer Acceptance Rate: 72.50%
Dashboard Previews
1. Executive Overview
Tracks top-level hiring KPIs, final candidate outcomes (Rejected, Hired, Withdrawn), monthly application vs. hire trends, and departmental performance.

2. Source Effectiveness & Bottlenecks
Evaluates sourcing channels on hire rate versus speed-to-hire, highlights departmental withdrawal rates, and compares offer acceptance across channels.

3. Diversity & Equity Parity
Analyzes applicant-to-hire conversion parity across gender and demographic categories, with granular departmental breakdowns of hire rates, offer acceptance, and withdrawals.

Key Insights & Findings
Funnel Conversion Breakdown
Stage	Candidates Reached	Stage Conversion %	Overall Pass-Through %
Applied	1,520	—	100.0%
Screening	880	57.9%	57.9%
Technical Interview	396	45.0%	26.1%
HR Interview	243	61.4%	16.0%
Offer Extended	160	65.8%	10.5%
Hired	116	72.5%	7.6%
Major Operational Takeaways
* Engineering Bottleneck: The Screening → Technical Interview transition takes an average of 15.6 days in Engineering (more than double the ~7-day average of every other department). This delay drives Engineering's 7.46% withdrawal rate—the highest in the company—and stretches its average time-to-fill to 51.79 days.
* Top Performing Source: Referrals deliver the highest overall hire rate (10.48%), highest offer acceptance rate (81.48%), and fastest time-to-fill (37.05 days). By comparison, Agency hires convert at only 5.06% and take 41.63 days to fill.
* Departmental Velocity: Sales leads in overall hire rate (11.15%, 35 hires from 314 applicants) with a low withdrawal rate (1.91%), while HR maintains the lowest withdrawal rate overall (1.20%).
* Diversity & Representation: Overall female candidates convert at 7.50% compared to 6.27% for male candidates. However, segmenting by department and seniority highlights specific parity gaps—such as a lower female offer acceptance rate in Engineering (57.14%) compared to Finance (81.25%).
Repository Structure
HR_Analytics/
├── generate_recruitment_data.ipynb   # Python data generation + SQLite analytics & master view export
├── 01_executive_overview.png         # Executive Overview dashboard screenshot
├── 02_executive_overview.png         # Source Effectiveness & Bottlenecks screenshot
├── 03_executive_overview.png         # Diversity & Equity Parity screenshot
└── README.md                         # Project documentation


Methodology & Technical Stack
* Python (pandas, numpy): Generates three reproducible relational datasets (requisitions.csv, candidates.csv, and hiring_stages.csv) using fixed random seeds (seed=42) with realistic stage-transition probabilities, departmental bottlenecks, and referral boosts.
* SQL / SQLite: Loads the CSVs into hr_recruitment.db and executes analytical queries using:
    * CTEs & LAG / FIRST_VALUE: Stage-over-stage funnel conversion rates and transition velocity.
    * DENSE_RANK(): Departmental source effectiveness rankings.
    * SUM() OVER(): Diversity representation share across role levels and hiring stages.
    * Master View (vw_recruitment_funnel_master): Pivots event-level data into a clean, BI-ready table with SLA tracking (Met SLA / Missed SLA) and exports recruitment_master.csv.
* Looker Studio: Connects to recruitment_master.csv to power interactive dashboards with department, source, and role-level filters.
How to Run Locally

1. Clone this repository: git clone https://github.com/ankitaacharya22/HR_Analytics.git
cd HR_Analytics
2. Open and run generate_recruitment_data.ipynb in Jupyter Notebook or Google Colab.
3. The notebook will automatically generate:
   requisitions.csv, candidates.csv, and hiring_stages.csv
   hr_recruitment.db (SQLite database)
   recruitment_master.csv (BI-ready master view)
4. Connect recruitment_master.csv to Looker Studio (or Power BI / Tableau) to recreate or extend the dashboards.

