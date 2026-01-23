# GoFast Scooter — Statistical Analysis & Hypothesis Testing

Statistical analysis of GoFast scooter rental data: user behavior, trip patterns, revenue, and hypothesis testing.

## Overview
This repository contains an end-to-end analytical project for **GoFast** (scooter-sharing service).  
The analysis covers data preprocessing, exploratory data analysis (EDA), dataset merging, **monthly revenue per user** calculation, and hypothesis testing to support business decisions.

## Notebooks
- **English version:** [`GoFast_Scooter_Statistical_Analysis_en.ipynb`](GoFast_Scooter_Statistical_Analysis_en.ipynb)
- **Russian version:** [`GoFast_Scooter_Statistical_Analysis_rus.ipynb`](GoFast_Scooter_Statistical_Analysis_rus.ipynb)

## Project Plan (Workflow)
1. Load the data and validate the structure
2. Preprocessing: data types, missing values, duplicates, basic sanity checks
3. EDA: distributions and group comparisons
4. Merge tables and prepare a unified dataset for calculations
5. Calculate **monthly revenue per user**
6. Test hypotheses and formulate conclusions and recommendations

## Data Description

### `users_go.csv`
| Column | Description |
|---|---|
| `user_id` | Unique user identifier |
| `name` | User name |
| `age` | User age |
| `city` | City |
| `subscription_type` | Subscription type (`free`, `ultra`) |

### `rides_go.csv`
| Column | Description |
|---|---|
| `user_id` | Unique user identifier |
| `distance` | Distance traveled per ride session (meters) |
| `duration` | Session duration (minutes) — from “Start ride” to “End ride” |
| `date` | Ride date |

### `subscriptions_go.csv`
| Column | Description |
|---|---|
| `subscription_type` | Subscription type |
| `minute_price` | Price per minute for the subscription |
| `start_ride_price` | Ride start fee |
| `subscription_fee` | Monthly subscription fee |

> The repository also includes `users_go_en.csv` (an English-labeled version of the users table).

## Repository Contents
├── GoFast_Scooter_Statistical_Analysis_en.ipynb
├── GoFast_Scooter_Statistical_Analysis_rus.ipynb
├── rides_go.csv
├── subscriptions_go.csv
├── users_go.csv
├── users_go_en.csv
└── README.md

## Tech Stack
- Python
- pandas, numpy
- matplotlib (visualization)
- scipy.stats (hypothesis testing)

## How to Run
### Option 1: Run locally
1. Clone the repository:
   ```bash
   git clone https://github.com/annaworobyeva-stack/GoFast-Scooter-Statistical-Analysis.git
   cd GoFast-Scooter-Statistical-Analysis
   
