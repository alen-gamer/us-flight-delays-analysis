# ✈️ US Commercial Flight Delays & Cancellations Analysis (2015)

An exploratory data analysis (EDA) project examining **5.8+ million domestic US flights** from the U.S. Department of Transportation (DOT) dataset to uncover airline reliability, hourly delay patterns, and primary operational bottlenecks.

## 🛠 Tech Stack & Skills
* **Python** (`Pandas`, `NumPy`) – Data cleaning, filtering, aggregation, and relational table joins (`pd.merge`).
* **Plotly Express** – Interactive data visualizations (bar, line, and donut charts).
* **Jupyter Notebook / VS Code** – End-to-end reproducible analysis workflow.

---

## 📊 Key Findings & Visualizations

### 1. Airline Punctuality: Low-Cost vs. Legacy Carriers
* **Spirit Airlines** (14.5 min avg arrival delay) and **Frontier Airlines** (12.5 min) had the highest average delays and delay rates.
* **Alaska Airlines** (-1.0 min avg arrival delay) and **Delta Air Lines** (0.2 min) led the industry in on-time performance.

![Airline Delays](airline_delays.png)

### 2. The "Snowball Effect" Throughout the Day
* Delays are lowest at **05:00 AM** (flights arrive an average of **3.8 minutes early**).
* Delays accumulate steadily hour-by-hour as schedules tighten, peaking between **18:00 and 20:00** (~15 min departure delay, ~10 min arrival delay).

![Hourly Snowball Effect](hourly_snowball.png)

### 3. Root Cause Analysis of Delay Minutes
* **Late Arriving Aircraft (39.8%)** and **Airline/Carrier Issues (32.2%)** account for **72% of all delay minutes**, directly driving the afternoon snowball effect.
* **Weather** directly accounts for only **4.95%** of total delay minutes.

![Delay Causes](delay_causes.png)

---

## 📁 Project Structure
* `flight_analysis.ipynb` – Complete Jupyter Notebook containing data cleaning, table merges, aggregations, and Plotly visualizations.
* `*.png` – Exported static figures from the interactive charts.
* **Dataset Source:** [2015 Flight Delays and Cancellations (Kaggle / U.S. DOT)](https://www.kaggle.com/datasets/usdot/flight-delays)
