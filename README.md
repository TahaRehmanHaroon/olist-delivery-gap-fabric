# Why Northeast Customers Wait Twice as Long — And the Delivery Promise That Fixes It

**Olist Data Engineering Track · Introduction to Data Science**  
**Author:** Taha Rehman Haroon · **Instructor:** Dr. Khwaja Qasim

End-to-end data engineering and analytics project built on **Microsoft Fabric** and **Power BI**, analyzing why Northeast Brazil orders arrive late nearly twice as often as Southeast orders—and quantifying a distance-aware delivery promise fix.

---

## Executive Summary

| Metric | Northeast (Focus) | Southeast (Reference) | Key Takeaway |
|---|---:|---:|---|
| **Late Rate vs. Promise** | **14.3%** | 7.5% | Nearly 2× as often late |
| **Median Delivery Time** | **17.3 days** | 8.7 days | Twice the wait time |
| **Average Review Score** | **3.97** | 4.18 | Lower customer satisfaction |
| **Delivered Orders Analysed** | **9,044** | 66,173 | Core comparison scope |

- **The Cause:** **84%** of Northeast orders ship from Southeast sellers, and only **4.8%** use a local Northeast seller. Past **1,000 km**, the late-rate gap opens sharply; below 1,000 km, both regions perform similarly.
- **The Fix (Headline — Fix A):** Setting a **distance-aware delivery promise (+8 days on routes of 1,000 km or more)** avoids approximately **398 late orders per year**—cutting the Northeast late rate from **14.3%** down to **7.0%** (at or below the Southeast's 7.5%).
- **Supporting Move (Fix B — Not Statistically Significant):** Recruiting ~37 new Northeast sellers in under-supplied categories (`health_beauty`, `watches_gifts`, `sports_leisure`, `bed_bath_table`, `furniture_decor`) could move ~540 orders/year locally (+10 pts), avoiding ~17 late orders/year (5.7 days faster per order moved).
- **Why Delivery, Not Retention?** Only ~3% of Olist customers ever order twice, so delivery reliability offered the clearest, most measurable gap to address.

---

## Power BI Dashboard

### Page 1 — The Gap
> Late rate vs. promise, median delivery time, average review score, Brazil state bubble map, late rate by region, and monthly trend (Northeast above Southeast in 18 of 20 months).

<img width="2560" height="1440" alt="page1" src="https://github.com/user-attachments/assets/0e310cb3-df17-4297-9520-6b5647ccae71" />


### Page 2 — Why (The Cause)
> Late rate by seller-to-customer distance (km), seller-region shipping mix (84% Southeast), and Northeast local vs. out-of-region seller comparison (11.3% vs. 14.5% late rate).

<img width="2560" height="1440" alt="page2" src="https://github.com/user-attachments/assets/86124334-3702-4049-9e20-31d0c872a4dc" />


### Page 3 — What to Do (Impact Sizing)
> Fix A headline (398 late orders avoided/year, +8 promise days on routes ≥ 1,000 km), before/after late rate and promise comparisons, and Fix B supporting scenario.

<img width="2560" height="1440" alt="page3" src="https://github.com/user-attachments/assets/6ba6bbb9-9c6f-4db6-bb7c-e5b1fd5cbd45" />


---

## Architecture & Pipeline

```text
Olist CSVs (9 source tables)
  └─► Bronze (raw, as received)
        └─► Silver (typed, cleaned, quarantined)
              └─► Gold (star schema + impact tables)
                    └─► Power BI Semantic Model (10 tables, 3 relationships, 47 DAX measures, 3 pages)


