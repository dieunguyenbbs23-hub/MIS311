<div style="font-family: 'Times New Roman', Times, serif; line-height: 1.6;">

# MIS 311: Introduction to Business Analytics
## Individual Assignment 1: Most Visited Countries Analysis

### 1. Data Overview
This exploratory data analysis evaluates global international tourist arrival patterns using a dataset sourced from World Bank historical records combined with actual figures for 2022–2023 and predictive travel forecasts for 2024. The dataset comprises 206 rows and 6 columns, capturing essential travel metrics across various territories. The primary variables analyzed include country names, predicted 2024 arrivals in millions, historical arrival figures for 2022 and 2023, and baseline historical metrics provided by the World Bank.

### 2. Data Cleaning
The data cleaning process began by identifying and removing 3 duplicate country records—specifically Eritrea, Montenegro, and Brunei—using Excel's *Remove Duplicates* feature on the country column to maintain unique global entries. For missing value management, records with missing data in the 2024 predictive arrivals column were filtered out to concentrate the analysis strictly on the top 50 global travel destinations. Missing values in historical columns (2022–2023) were intentionally preserved rather than imputed, preventing artificial distortion of post-pandemic tourism recovery trajectories. Finally, the cleaned dataset was sorted in descending order based on 2024 predicted arrivals to highlight the leading market destinations.

### 3. Descriptive Statistics & Key Insights
Descriptive statistical analysis of the top 50 destinations reveals a cumulative predicted arrival total of 1,205.1 million international tourists in 2024, with a mean of 24.1 million visitors and a median of 16.8 million visitors per country.

#### Key Insight 1: Market Concentration and Structural Skewness
The substantial disparity between the mean (24.1M) and the median (16.8M) indicates a right-skewed distribution where international tourism demand is heavily concentrated in a select group of powerhouse nations. Leading destinations such as France (89.4M), Spain (83.7M), and the United States (79.3M) capture a disproportionate share of global travel volume due to superior infrastructure, established brand appeal, and high connectivity. Consequently, destination management organizations in smaller markets must focus on niche tourism experiences rather than attempting to compete directly with these dominant global hubs.

![Top 7 Destinations 2024](Top%207%20Most%20Visited%20Countries%20Predicted%20for%202024.png)

#### Key Insight 2: Multi-Year Post-Pandemic Recovery Trajectory
Tracking multi-year arrival data from 2022 to 2024 demonstrates a robust recovery trajectory across major international markets, exemplified by the United States expanding from 50.87M in 2022 to 79.3M in 2024 and Italy growing from 49.81M to 64.5M. This upward momentum reflects the full lifting of global border restrictions, pent-up consumer travel demand, and restored international airline capacities. The steady multi-year surge underscores the resilient nature of global travel, offering strategic opportunities for hospitality and aviation sector investments.

![Arrivals Trend 2022-2024](Tourist%20Arrivals%20Trend%20%282022%20-%202024%20Forecast%29.png)

</div>
