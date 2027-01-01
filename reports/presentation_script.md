# Cricket World Cup 2023 Analysis — Video Presentation Script

## 1. Introduction

Hi everyone! Today, I'm going to present my data analysis project based on the ICC Men's Cricket World Cup 2023.

The main objective of this project was to analyze cricket match data and identify patterns in team performance, individual player performance, stadium conditions, and match results.

Rather than looking only at match scores, I wanted to explore the data and find useful insights. I used Python, Pandas, Matplotlib, Plotly, Excel, and MySQL. Google Colab was used as the analysis environment.

## 2. Understanding the Dataset

I started with the `World-Cup-2023-Schedule.csv` dataset. I loaded it using Pandas and inspected its structure.

I used functions such as `head()`, `info()`, `describe()`, and `isnull().sum()` to understand the rows, columns, data types, summary statistics, and missing values.

This initial inspection helped me understand what preparation was needed before analysis.

## 3. Data Cleaning and Preparation

Next, I checked the data for missing values, duplicate records, and inconsistent formats. I handled these issues where required and corrected data types so the information could be analyzed consistently.

I also used Excel for initial inspection and cleaning. The purpose of this stage was to improve data quality before drawing conclusions.

## 4. Exploratory Data Analysis

I divided the exploratory analysis into a few areas.

### Player performance

I analyzed the best scorer and best bowler in each match. Based on the reported project results, Daryl Mitchell was identified as the best scorer in three matches, while Adam Zampa was identified as the best bowler in five matches.

### Stadium analysis

I compared match outcomes across venues to explore whether some stadiums appeared more favorable to teams batting first or bowling first. Wankhede Stadium was identified as the best venue for batting first, while Ekana Stadium was identified as the best venue for bowling first.

### Player of the Match analysis

I analyzed the distribution of Player of the Match awards. Travis Head and Mohammad Shami received three awards each. When players were grouped by profile, batsmen and all-rounders were the most frequent winners, with 15 awards each.

### Team performance

I also compared player-profile contributions across teams. Australia's all-rounders received six Player of the Match awards, while India's batsmen received five. The venue-wise analysis showed three awards for all-rounders in Kolkata and three for batsmen in Bengaluru.

## 5. Match Outcome Analysis

I compared wins by runs and wins by wickets.

In the reported results, India won five matches by runs and five by wickets. Australia won four matches by runs and five by wickets.

This comparison helped show the different ways teams achieved their wins during the tournament.

## 6. Visualizations

I used Matplotlib for static charts and Plotly for interactive visualizations. The charts helped communicate player comparisons, award distributions, venue patterns, and match outcomes more clearly than tables of numbers alone.

MySQL was also used for structured querying as part of the project workflow.

## 7. Conclusion

To summarize, this project gave me practical experience in loading and cleaning data, performing exploratory data analysis, querying structured data, and presenting findings through visualizations.

It also showed me how raw sports data can be converted into insights about players, teams, venues, and match outcomes.

Thank you!

---

**Presentation reminder:** Verify every statistic against your notebook and dataset before recording. When possible, show the actual notebook cells and charts while explaining each result.
