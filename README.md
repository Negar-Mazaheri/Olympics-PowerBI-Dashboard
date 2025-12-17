# 🏅 Olympic Games Data Analysis: Power BI Project
<p align="center">
  <img src="firstpage.png" alt="Adventure Works 2020 Power BI Dashboard" width="800">
</p>

This repository contains a comprehensive **Power BI Dashboard** analyzing historical data from the Olympic Games, dating back to the **1896 Summer Olympics**. The project explores athlete demographics, national performance, and sport-specific trends.

---

## 📊 Project Overview

The dashboard analyzes a dataset of **135,570 athletes** and **39,780 medals**. It provides a deep dive into the physical characteristics of competitors and the historical dominance of various National Olympic Committees (NOCs).

### 🔑 Key KPIs

* **Total Athletes:** 135,570
* **Total Medals Awarded:** 39,780
* **Male Athletes:** 101,590 (74.93%)
* **Female Athletes:** 33,980 (25.07%)
* **First Recorded Olympic Games:** 1896 Summer Olympics

---

## 🔍 Key Visualizations & Insights

### 1️⃣ Medal Distribution by Nation

The **United States (USA)** leads significantly in total medal counts with over **5.6K medals**, followed by the **Soviet Union (URS)** and **Germany (GER)**.

* **USA Medal Breakdown:**

  * 🥇 Gold: ~2.6K
  * 🥈 Silver: ~1.6K
  * 🥉 Bronze: ~1.4K

* **Seasonality of Medals:**

  * **Summer Olympics:** 85.68%
  * **Winter Olympics:** 14.32%

---

### 2️⃣ Athlete Physical Profiles

The dashboard includes histograms analyzing the physical attributes of Olympic athletes:

* **Age Distribution:**

  * The most common age group is **20–29 years**, accounting for approximately **178K entries**.

* **Weight Distribution:**

  * **60–69 kg:** ~58K athletes
  * **70–79 kg:** ~55K athletes

* **Height Distribution:**

  * Most athletes fall between **150 cm and 190 cm**.

---

### 3️⃣ Sport & Event Performance

* **Top Sport:**

  * **Athletics** is the most decorated sport with roughly **4K medals**:

    * Female: ~1.3K
    * Male: ~2.7K

* **Top Event:**

  * **Men’s 4×400 metres relay** holds the highest medal count with **323 medals**.

* **Elite Athletes Tracked:**

  * **Paavo Nurmi:** 12 medals
  * **Carl Lewis:** 10 medals
  * **Usain Bolt:** 8 medals

---

## 🧭 Interactive Features & Analysis Tools

This dashboard is built for deep exploration using advanced Power BI functionalities to reveal hidden patterns in the Olympic data.

### 🔍 Advanced Analytics Features

* **Physical Metric Grouping:** Individual data points for **Weight** and **Height** are organized into bins (e.g., 10 kg weight intervals and height categories). This transforms scattered values into clear distribution profiles across different sports.

* **Age Binning:** Athletes are grouped by decades (e.g., **10–19**, **20–29**) to visualize peak performance windows for various Olympic disciplines.

* **Drill-Through Actions:** Users can right-click on specific sports or teams to **drill through** from high-level medal summaries to detailed views showing individual athletes and events.

### 🎛️ Dynamic Slicers

* **Season Slicer:** Toggle between **Summer** and **Winter** Games to instantly update medal counts and athlete participation.

* **Sex Slicer:** Filter visuals by **Male (M)** or **Female (F)** to compare historical participation trends and success rates.

* **NOC & Region Slicers:** Focus on specific **National Olympic Committees (NOCs)** to analyze country-level strengths and athlete profiles.

* **Medal Type Filter:** Break down performance by **Gold**, **Silver**, and **Bronze** medals to identify podium dominance.

---

## 🛠️ Tools Used

* **Power BI Desktop:** Data modeling and interactive visualizations
* **DAX:** Calculation of medal percentages by sex and season
* **Data Transformation:**

  * Binning and grouping applied to **Age**, **Weight**, and **Height** for clearer distribution analysis

---

## 📂 How to Use

1. **Clone** this repository.
2. Open the `.pbix` file using **Power BI Desktop**.
3. Use the **Slicers** for `Season`, `Sex`, and `NOC` to dynamically filter data across all report pages.

---

✨ This project demonstrates how historical Olympic data can be transformed into meaningful insights using Power BI.
