# ✈️ Flight Delays Analysis

## Overview
This project investigates **flight delay patterns** across different airlines and airports to understand what factors contribute to late arrivals.  
By analyzing real-world flight data, it uncovers patterns based on **departure time, distance, carrier, and delay duration**, providing insights into aviation performance and reliability.

---

## Objectives
- Analyze **flight delay trends** across multiple airlines.  
- Identify relationships between **flight distance, departure time, and delay duration**.  
- Visualize flight data to detect operational inefficiencies.  
- Draw actionable insights on **which airlines and routes experience the most delays**.

---

## Dataset
**File:** `flights-delays.csv`  

This dataset contains information about domestic flights, including delay duration and other flight details.  

| Column Name | Description |
|--------------|-------------|
| `flight_number` | Unique identifier for each flight |
| `airline` | Airline carrier name |
| `origin` | Departure airport code |
| `destination` | Arrival airport code |
| `distance` | Distance of the flight (in miles) |
| `departure_delay` | Minutes delayed at departure |
| `arrival_delay` | Minutes delayed at arrival |
| `day_of_week` | Numeric code for day of the week (1–7) |
| `cancelled` | Indicates if the flight was canceled |

---

## Key Steps and Analysis

### 1. Data Loading and Exploration
- Imported the dataset using **pandas**.  
- Displayed initial records and checked for missing or inconsistent data.  
- Verified data types and dimensions for preprocessing.

### 2. Data Cleaning
- Handled missing or negative delay values.  
- Converted categorical columns (like `airline` and `origin`) into readable formats.  
- Filtered out canceled flights for accurate delay analysis.

### 3. Exploratory Data Analysis (EDA)
- Calculated **average arrival delay** per airline using `groupby()`.  
- Compared **departure vs. arrival delays** to identify compounding effects.  
- Examined whether **longer routes** were more likely to experience delays.  

### 4. Visualizations
Used **Matplotlib** and **Seaborn** to create:  
- **Bar plots** showing average delay by airline.  
- **Scatter plots** of flight distance vs. delay duration.  
- **Heatmaps** to visualize delay patterns by day of the week and airline.

---

## Key Insights
- Certain airlines consistently exhibited **higher average delays**, indicating operational inefficiencies.  
- **Morning flights** tended to be more punctual compared to evening departures.  
- **Longer flights** didn’t always correlate with higher delays — suggesting other influencing factors such as scheduling or airport congestion.  
- Delay patterns varied significantly between **weekdays and weekends**.

---

## Tools & Libraries
- **Python**  
- **Pandas** for data manipulation  
- **Matplotlib** and **Seaborn** for visualization  
- **Google Colab** for analysis and plotting  

---

## Author
Developed as a **data analysis and visualization project** to understand flight punctuality and airline efficiency using real-world flight delay data.
