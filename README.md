# 🚦 Traffic Accident Data Analysis

## 📌 Project Overview
This project analyzes US traffic accident data to identify patterns related to:

- Road conditions  
- Weather conditions  
- Time of day  
- Accident hotspots  

The goal is to discover factors that contribute to accidents and visualize trends to support road safety improvements.

---

## 📂 Dataset
- **Dataset Name:** US Accidents (March 2023)
- **Source:** Kaggle US Accidents Dataset
- **Format:** CSV
- **Key Features Used:**
  - Start_Time
  - City
  - Severity
  - Weather_Condition
  - Visibility(mi)

---

## 🛠️ Tools & Technologies
- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn

---

## 📊 Analysis Performed

### 1️⃣ Time-Based Analysis
- Extracted hour and day from accident timestamps
- Identified peak accident hours
- Compared weekday vs weekend accidents

### 2️⃣ Weather Analysis
- Analyzed top weather conditions during accidents
- Found higher accidents during rain, fog, and low visibility

### 3️⃣ Road Condition Analysis
- Studied visibility impact on accident frequency

### 4️⃣ Severity Analysis
- Examined distribution of accident severity levels

### 5️⃣ Hotspot Detection
- Identified cities with the highest number of accidents

---

## 📈 Visualizations
- Accidents by hour of day  
- Accidents by day of week  
- Weather condition impact  
- Visibility distribution  
- Severity distribution  
- Top accident hotspot cities  

---

## 🔍 Key Findings
- Accidents are most frequent during peak commute hours  
- Weekdays have more accidents than weekends  
- Poor weather and low visibility increase accident risk  
- Most accidents fall under moderate severity  
- Some cities show consistently high accident counts  

---

## ▶️ How to Run

1. Open Google Colab  
2. Upload dataset CSV file  
3. Install required libraries (if needed):
   ```python
   pip install pandas matplotlib seaborn
