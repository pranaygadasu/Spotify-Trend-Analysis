# Spotify Trend Analysis Dashboard

## Problem

Understanding what makes music popular is not straightforward. Metrics like popularity, energy, and danceability interact in complex ways, and raw datasets do not directly reveal these patterns.

This project focuses on analyzing Spotify data to identify trends in music popularity, artist dominance, and audio feature relationships.

---

## Objective

To build an interactive dashboard that allows exploration of:

- Top artists and tracks over time  
- Changes in music trends across years  
- Relationship between audio features and popularity  
- Audience preference patterns  

---

## Dashboard Overview

The dashboard is designed as an interactive analytical tool with:

- KPI cards (Total Tracks, Artists, Popularity)
- Artist and song-level breakdowns
- Time-based trend analysis
- Audio feature exploration (Energy, Danceability, Valence)

Users can filter data dynamically using:

- Artist filter  
- Language filter  
- Year filters (separate controls for different analytical views)

---

## Key Design Decisions

### 1. Separation of Filters
Two different year filters were used:
- One for **top artists & songs**
- One for **overall trend analysis**

This avoids mixing aggregated insights with detailed breakdowns.

---

### 2. Focus on Audio Features
Instead of only showing popularity, the dashboard includes:

- Energy  
- Danceability  
- Valence  

to understand **why certain tracks perform better**

---

### 3. Multi-Level Analysis
The dashboard allows:

- High-level overview (KPIs)
- Mid-level insights (artist trends)
- Low-level details (track-level analysis)

---

## Key Insights

- A small group of artists dominate the dataset in terms of popularity  
- Tracks with higher energy and danceability tend to perform better  
- Popularity trends vary across years, indicating shifting audience preferences  
- Valence (positivity) does not strongly correlate with popularity in all cases  

---

## What This Project Demonstrates

- Ability to design interactive dashboards using Power BI  
- Understanding of data modeling and KPI design  
- Translating raw data into meaningful insights  
- Structuring dashboards for both exploration and decision-making  

---

## Tech Stack

- Power BI  
- Power Query (data cleaning)  
- DAX (calculated measures)  

---

## Future Improvements

- Add genre-level analysis  
- Build predictive model for hit songs  
- Integrate real-time Spotify API data  
