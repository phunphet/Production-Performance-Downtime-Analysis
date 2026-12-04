Production Performance & Downtime Analysis

Note: This project uses synthetic data created for analytical practice. It does not contain real factory data.

1. Project Overview

This project analyzes production performance, product defects, and machine downtime in a simulated manufacturing environment.

The objectives are to:

* Monitor production performance and quality.
* Compare defect rates across production shifts and machines.
* Identify downtime patterns by machine and reason.
* Highlight potential areas for operational improvement.

2. Dataset Overview

The project uses two synthetic datasets:

Production Dataset

* 252 production lots
* 14 days of production data
* 3 production shifts: Morning, Afternoon, and Night
* 7 registered machines (M01–M07)

Downtime Dataset

* 25 downtime events
* Downtime recorded by machine and reason

3. Key Performance Indicators (KPIs)

KPI	Result
Total Units Produced	252,481
Total Defect Units	7,145
Overall Defect Rate	2.83%
Total Production Lots	252
Total Downtime	1,425 minutes
Total Downtime Events	25
Average Downtime per Event	57 minutes
Longest Downtime	90 minutes

4. Production Analysis

4.1 Defect Rate by Shift

Shift	Defect Rate
Morning	2.13%
Afternoon	2.14%
Night	4.24%

4.2 Defect Rate by Machine

Machine	Defect Rate
M01	2.48%
M02	2.62%
M03	2.49%
M04	4.14%
M05	2.67%
M06	2.66%
M07	N/A

M07 had no production records during the analyzed period. Therefore, its defect rate is not applicable.

5. Key Findings

Finding 1: Night Shift Quality Performance

The Night Shift recorded the highest defect rate at 4.24%, nearly double the Morning Shift (2.13%) and Afternoon Shift (2.14%).

Finding 2: Machine M04 Quality Performance

Machine M04 had the highest defect rate at 4.14%, significantly higher than the other active machines (2.48%–2.67%).

These findings highlight the Night Shift and Machine M04 as priority areas for further investigation.

6. Downtime Analysis

Downtime was analyzed by machine and by reason.

6.1 Downtime by Machine

Machine	Downtime (minutes)
M01	360
M02	315
M03	90
M04	165
M05	210
M06	285
Total	1,425

6.2 Downtime by Reason

Reason	Downtime (minutes)
Changeover	345
No material	420
Jam	330
Repair	330
Total	1,425

The highest downtime was associated with No material (420 minutes).

7. Data Quality Checks

The following data quality issues were identified:

* 8 missing defect records out of 252 production lots.
* Machine M07 had no production records during the analyzed period.
* Missing defect records were handled separately from complete records.
* Zero-production cases were not treated as a 0% defect rate.

8. Tools and Skills

* Microsoft Excel
* Data Cleaning
* KPI Analysis
* Summary Analysis
* Data Visualization
* Dashboard Reporting

9. Dashboard Contents

The dashboard includes:

* Production Overview
* Defect Rate by Shift
* Defect Rate by Machine
* Downtime Overview
* Downtime by Machine
* Downtime by Reason
* Key Findings

10. Project Objective

This project demonstrates practical data analysis skills by transforming raw manufacturing data into meaningful insights that can support production quality monitoring and operational decision-making.

11. Dashboard Preview

![Production Performance Dashboard](IMG_0077.jpeg)
