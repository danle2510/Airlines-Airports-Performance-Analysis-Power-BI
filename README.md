# ✈️ Airlines & Airports Performance Analysis | Power BI


<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/0460e12d-edd4-481b-9e35-0bbb0104f076" />


---

## 📑 Table of Contents
1. [📌 Background & Overview](#-background--overview)
2. [📂 Dataset Description & Data Structure](#-dataset-description--data-structure)
3. [🧹 Data Cleaning & Transformation](#-data-cleaning--transformation)
4. [📊 Key Insights & Visualizations](#-key-insights--visualizations)
5. [🔎 Final Conclusion & Recommendation](#-final-conclusion--recommendation)

---

## 📌 Background & Overview

### 📖 What is this project about?
This project analyzes **5.82M U.S. domestic flights in 2015** to find out **what drives delays and cancellations**, which **airlines, time slots and routes** perform worst, and where operations teams should act first to improve on-time performance.

### 👤 Who is this project for?
✔️ Airline Operations Manager  
✔️ Network & Schedule Planning team  
✔️ Airport Operations team  
✔️ Customer Experience team  

### ❓Business Questions:
✔️ How does on-time performance change over the year?  
✔️ What are the main causes of delays and cancellations?  
✔️ Which airlines perform best and worst, and why?  
✔️ When (month, weekday, hour) are delays most likely?  
✔️ Does route distance affect performance, and which routes need attention?  

### 🎯Project Outcome:
<!-- TODO: re-check every number after the KPI fix (Part 3) -->
- Out of **5.82M flights**, **82.1%** arrived on time, **17.9%** were delayed and **1.5%** were cancelled, with an average delay of **~61 minutes**.
- **Late Aircraft (39.8%)** and **Airline (32.2%)** cause **~72%** of all delay minutes, while **Weather** causes only **~5%** → delays are mainly an **operations problem**.
- **Weather** causes **54.4%** of cancellations, and cancellations **peak in February**.
- **Spirit Air Lines** has the highest delay rate (**28.8%**), well above the average (**17.9%**).
- Delays **build up through the day** as aircraft fly several legs → early disruptions spread across the network.

---

## 📂 Dataset Description & Data Structure

### 📌 Data Source
- **Source:** U.S. Department of Transportation, Bureau of Transportation Statistics (BTS), *2015 Flight Delays and Cancellations* (Kaggle)
- **Size:** ~5.8M flights, 14 airlines, 322 airports
- **Period:** Jan – Dec 2015
- **Extra source:** BTS *Master Coordinate* table, used to fix the October airport codes (see [Data Cleaning](#-data-cleaning--transformation))

### 📊 Data Structure & Relationships

#### 1️⃣ Tables Used:

✈️ **Table 1: fact_flights**

| Column | Description |
|---|---|
| Flight_date | Flight date |
| AIRLINE | Airline code |
| FLIGHT_NUMBER / TAIL_NUMBER | Flight and aircraft ID |
| ORIGIN_AIRPORT / DESTINATION_AIRPORT | Origin and destination airport (IATA) |
| SCHEDULED_DEPARTURE / DEPARTURE_TIME | Planned vs actual departure |
| DEPARTURE_DELAY / ARRIVAL_DELAY | Delay in minutes |
| DISTANCE | Route distance (miles) |
| CANCELLED / DIVERTED | Cancelled or diverted flag |
| CANCELLATION_REASON | A = Airline, B = Weather, C = National Air System, D = Security |
| Departure_Status / Arrival_Status | Early, On-time, Delayed, Cancelled, Diverted |

⏱️ **Table 2: fact_delay_causes**

| Column | Description |
|---|---|
| Flight_date | Flight date |
| AIRLINE | Airline code |
| ORIGIN_AIRPORT / DESTINATION_AIRPORT | Route |
| Delay Cause | Late Aircraft, Airline, Air System, Weather, Security |
| Delay Minutes | Delay minutes caused by this reason |

🏢 **Table 3: dim_airlines**

| Column | Description |
|---|---|
| IATA_CODE | Airline code |
| AIRLINE | Airline name |

🛫 **Table 4: dim_origin_airports / dim_destination_airports**

| Column | Description |
|---|---|
| IATA_CODE | Airport code |
| AIRPORT | Airport name |
| CITY / STATE / COUNTRY | Location |
| LATITUDE / LONGITUDE | Coordinates |

❌ **Table 5: dim_cancellation_codes**

| Column | Description |
|---|---|
| CANCELLATION_REASON | Code (A/B/C/D) |
| CANCELLATION_DESCRIPTION | Reason name |

📅 **Table 6: dim_date**

| Column | Description |
|---|---|
| Date | Calendar date |
| Month / Month number | Month name and number |
| Day of Week | Weekday |

#### 2️⃣ Data Relationships:

| From Table | To Table | Join Key |
|---|---|---|
| dim_date | fact_flights, fact_delay_causes | Date |
| dim_airlines | fact_flights, fact_delay_causes | Airline code |
| dim_origin_airports | fact_flights, fact_delay_causes | Origin airport |
| dim_destination_airports | fact_flights, fact_delay_causes | Destination airport |
| dim_cancellation_codes | fact_flights | Cancellation reason |


<img width="1143" height="754" alt="image" src="https://github.com/user-attachments/assets/2311fcf1-91b5-4b08-b78c-f7608f06b2a6" />


---

## 🧹 Data Cleaning & Transformation

| Issue found | How it was fixed |
|---|---|
| **October 2015 airports were coded as 5-digit BTS Airport IDs** (e.g. `10397`) instead of IATA codes (`ATL`), so ~1/12 of flights could not join to the airport tables | Built an **ID → IATA mapping** from the BTS *Master Coordinate* table and replaced the codes in Power Query |
| Diverted flights were counted as cancelled | Added a separate **Diverted** status |
| No consistent definition of "delayed" | Used the BTS standard: **arrival delay ≥ 15 minutes** |
| Delay causes stored in 5 separate columns | **Unpivoted** into `fact_delay_causes` (one row per flight per cause) |
| Two fact tables were linked directly (many-to-many, both directions) | Rebuilt as a **star schema**: both facts connect to shared dimensions |

### 📐 KPI Definitions

| KPI | Definition |
|---|---|
| **Delay Rate** | Flights arriving ≥ 15 min late ÷ completed flights (excludes cancelled & diverted) |
| **On-Time Arrival Rate** | 1 − Delay Rate (includes early arrivals) |
| **Cancellation Rate** | Cancelled flights ÷ total flights |
| **Avg Delayed Minutes** | Average arrival delay of delayed flights only |
| **Recovery Rate** | Flights that departed late but still arrived on time ÷ flights that departed late |

---

## 📊 Key Insights & Visualizations

### 🔍 Dashboard Preview

### I. Overview

<img width="1329" height="736" alt="image" src="https://github.com/user-attachments/assets/96f30bed-b19c-4122-abd2-57073c02dfde" />


### 📌 Key Findings:
**1. Overall Performance**

- In 2015, **5.82M flights** were operated: **82.14%** arrived on time, **17.86%** were delayed and **1.54%** were cancelled. Delayed flights arrived **60.63 minutes** late on average.

-> About **1 in 6 flights is delayed**, and each delay costs passengers **about one hour**.

**2. Performance Over Time**

- Flight volume ranges from **~0.43M in February** (lowest) to **~0.52M in July** (highest). The on-time rate drops to **~77–78%** in **February and June** and peaks at **~87–88%** in **September and October**.

-> Punctuality is weakest in **winter and early summer**, and strongest in **early autumn**.

**3. Main Delay Causes**

- **Late Aircraft 39.84%**, **Airline 32.20%**, **Air System 22.88%**, **Weather 4.95%**, **Security 0.13%** of total delay minutes.

-> **~72%** of delay minutes come from **airline operations** (late incoming aircraft and airline issues), not from weather.

**4. Main Cancellation Causes**

- **Weather 54.35%**, **Airline/Carrier 28.11%**, **National Air System 17.52%**, **Security 0.02%**.

-> Weather causes **only ~5% of delay minutes** but is the **#1 reason flights get cancelled**.

**5. Airlines with the Highest Delay Rate**

- **Spirit 28.75%**, **Frontier 25.32%**, **JetBlue 21.79%**, **American Eagle 20.97%**, **United 19.90%**, compared with the average of **17.86%**.

-> Spirit and Frontier are delayed **1.4–1.6x more often** than the average.

**6. Flight Status Distribution**

- **60.16%** of flights arrived **early**, **20.44%** on time, **17.59%** delayed and **1.81%** were cancelled or diverted.

-> Most flights arrive **ahead of schedule**, which suggests airlines **pad their schedules**, yet 1 in 6 flights is still late.

---

### II. Airline Analysis


<img width="1325" height="736" alt="image" src="https://github.com/user-attachments/assets/4e006ac9-aabb-48fd-9368-0640dd281f7a" />



### 📌 Key Findings:
**1. Punctuality vs Delay Length**

- **Frontier (~68 min)**, **United (~67 min)** and **Spirit (~65 min)** have the longest average delays, while **Hawaiian (~42 min)** and **Alaska (~50 min)** have the shortest. Hawaiian and Alaska also lead on-time performance (**~88–90%**), while **Spirit (~71%)** and **Frontier (~75%)** are at the bottom.

-> The best carriers are **late less often and for less time**; Spirit and Frontier have the **weakest combination** on both measures.

**2. Delay Causes by Airline**

- **Late Aircraft** is the largest delay cause for most carriers and reaches **~50%** of delay minutes at **Southwest**. **Spirit (~43%)** and **Frontier (~36%)** have the highest share of **Air System** delays.

-> Southwest's **many short legs per aircraft** make it most exposed to knock-on delays, while Spirit and Frontier are hit harder by **airport and air traffic congestion**.

**3. Volume vs On-Time Performance**

- **Southwest** flies the most flights (**~1.26M**) at about the average on-time rate (**~81.5%**). **Delta** combines the second-largest network (**~0.87M flights**) with one of the best on-time rates (**~87%**). **Spirit** and **Frontier** are small carriers (**~0.1M flights each**) with the lowest on-time rates (**below 75%**).

-> **High volume does not mean poor punctuality**: Delta shows that a large network can still run on time.

**4. Recovery Rate**

- Only **29.82%** of flights that depart late still arrive on time.

-> Once a flight leaves late, it **rarely recovers in the air**, so delays must be **prevented at the gate**.

---

### III. Time & Route Analysis


<img width="1340" height="740" alt="image" src="https://github.com/user-attachments/assets/2e4af5de-9df4-474a-bfcf-44b0543deabd" />



### 📌 Key Findings:
**1. Seasonality**

- The cancellation rate peaks in **February (~4.7%)**, followed by **January (~2.6%)** and **March (~2.2%)**, and is lowest in **October–September (< 0.5%)**. Delay rates are highest in **June (~22–23%)** and **February (~22%)**, and lowest in **September–October (~12%)**.

-> **Winter weather** drives cancellations, while **summer peaks** drive delays; both periods need **extra operational buffers**.

**2. Time of Day**

- Among morning flights, **5 AM departures** have the lowest delay rate (**~6–7%**). The rate then **rises every hour**, reaching **~15–17% by 10–11 AM**. Red-eye flights (**1–4 AM**) also show high delay rates (**~15–20%**).

-> Delays **accumulate as the day goes on**, because aircraft fly back-to-back legs and early delays carry over. <!-- TODO: add the PM peak from the PM view -->

**3. Route Distance**

- **501–1000 mi** routes have the most delayed flights (**~0.36M**), as this is the busiest distance band. The **Recovery Rate falls** from **~33%** on short routes (**0–250 mi**) to **~25%** on long routes (**2000+ mi**), while the mix of flight outcomes stays **similar across all distance bands**.

-> **Distance is not the main driver** of delays, but long flights have **less chance to make up lost time**.

**4. Routes that Need Attention**

- Ranked by total delay minutes, the top routes are **SFO → LAX (215.6K min)** and **LAX → SFO (213.3K min)**, both with **~25%** delay rates on **~15K flights**. **ORD → LGA (166.8K min)** and **LGA → ORD (146.2K min)** follow, with the highest cancellation rates in the top list (**~3.9–4.2%**) and the lowest recovery rates (**~20–22%**).

-> Delay is concentrated on **busy shuttle routes between major hubs**; **SFO ⇄ LAX** alone accounts for **~429K delay minutes** a year.

---

## 🔎 Final Conclusion & Recommendation

| Aspect | Insight | Recommendation |
|:---:|---|---|
| **Delay Causes** | - **Late Aircraft (39.84%)** and **Airline (32.20%)** cause **~72%** of delay minutes; Weather only **4.95%**. | - **Protect turnaround time**: add buffer between legs and improve gate coordination.<br>- Keep **standby aircraft** at hub airports during peak periods. |
| **Time of Day** | - Delay rates are lowest at **5 AM (~6–7%)** and **rise every hour** as delays carry over between legs. | - Protect the **first flights of the day**, since early delays spread across the network.<br>- Add **ground staff and crew coverage** later in the day. |
| **Seasonality** | - Cancellations peak in **February (~4.7%)**, mostly due to **weather (54.35%)**. Delay rates peak in **June and February (~22%)**. | - Prepare **winter plans**: de-icing capacity, proactive rebooking, schedule buffers in Dec–Feb.<br>- Add **summer capacity buffers** for June–July. |
| **Airline Performance** | - **Spirit (28.75%)** and **Frontier (25.32%)** have the highest delay rates. **Delta** keeps **~87%** on time with **~0.87M flights**. | - **Benchmark against Delta, Alaska and Hawaiian** on turnaround and recovery practices.<br>- Track **On-Time Rate, Delay Rate and Recovery Rate** monthly per airline. |
| **Recovery** | - Only **29.82%** of late departures recover before arrival, falling to **~25%** on long routes. | - Focus on **preventing departure delays** at the gate rather than recovering in the air. |
| **Routes** | - **SFO ⇄ LAX (~429K delay min)** and **ORD ⇄ LGA (~313K delay min, ~4% cancelled)** are the most delay-heavy routes. | - Review **schedules, slot capacity and spare aircraft** on SFO ⇄ LAX and ORD ⇄ LGA.<br>- Set up **route-level monitoring** to act before delays escalate. |
