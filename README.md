📊 Website Traffic & Engagement Analysis (Google Analytics Data)
📌 Project Overview

This project analyzes website traffic data exported from Google Analytics to understand user behavior, traffic sources, engagement trends, and hourly performance patterns.

The analysis focuses on:

Traffic channel performance

User & session trends over time

Engagement metrics comparison

Hourly traffic distribution

Engaged vs Non-Engaged session analysis

🎯 Business Objectives

Identify top-performing traffic channels

Analyze user engagement patterns

Compare engaged vs non-engaged sessions

Detect peak traffic hours

Understand relationship between engagement rate and sessions

🛠️ Tech Stack

Python

Pandas – Data cleaning & transformation

NumPy – Numerical computation

Matplotlib – Time-series visualization

Seaborn – Statistical visualization

Jupyter Notebook

📂 Dataset Information

Source: Google Analytics Data Export

Format: CSV

Total Records: 3181

Time Period: April 2024 – May 2024

Granularity: Hourly Data

📊 Key Features

Channel Group

Date + Hour

Users

Sessions

Average Engagement Time per Session

Engaged Sessions per User

Events per Session

Engagement Rate

Event Count

🧹 Data Preprocessing

✔ Removed unnecessary header rows
✔ Renamed columns for clarity
✔ Converted DateHour into proper datetime format
✔ Converted numeric columns
✔ Extracted Hour feature for hourly traffic analysis
✔ Handled missing values

📈 Exploratory Data Analysis (EDA)
1️⃣ Sessions & Users Over Time

Time-series trend analysis

Compared total users and sessions hourly

2️⃣ Total Users by Channel

Aggregated users by traffic channel

Identified most dominant acquisition source

3️⃣ Average Engagement Time by Channel

Compared mean engagement time

Measured content effectiveness by source

4️⃣ Engagement Rate Distribution

Boxplot comparison across channels

Identified consistency and variability

5️⃣ Engaged vs Non-Engaged Sessions

Derived non-engaged sessions

Compared session quality per channel

6️⃣ Traffic by Hour & Channel

Created heatmap visualization

Identified peak engagement hours

7️⃣ Engagement Rate vs Sessions Over Time

Time-series comparison

Checked correlation between volume & engagement quality

🔍 Key Insights

Organic Social and Direct channels drive majority of traffic.

Engagement rate remains relatively stable across channels.

Peak traffic observed during evening hours.

Higher sessions do not always guarantee higher engagement rate.

Certain hours consistently show stronger engagement performance.

📊 Sample Visualizations

(Add screenshots here)

![Traffic Over Time](images/traffic_trend.png)
![Channel Analysis](images/channel_analysis.png)
![Heatmap](images/heatmap.png)
🚀 How to Run This Project
1️⃣ Clone Repository
git clone https://github.com/your-username/website-traffic-analysis.git
2️⃣ Install Dependencies
pip install pandas numpy matplotlib seaborn
3️⃣ Run Notebook
jupyter notebook

Open the notebook file and run all cells.

📌 Future Improvements

Build interactive dashboard using Streamlit

Perform correlation matrix analysis

Apply time-series forecasting

Build channel performance prediction model

👤 Author

Ashutosh Kumar
B.Tech CSE | Data Analytics Enthusiast
Focused on Data Analysis, Visualization & Business Insights
