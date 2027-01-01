# Cricket World Cup 2023 Analysis Using Python

## Project Overview
This project explores the ICC Men's Cricket World Cup 2023 data using Python. The goal is to identify useful insights about player performance, venues, Player of the Match awards, and match outcomes.

The analysis focuses on questions such as:
- Who were the leading match-level batting and bowling performers?
- Which venues appeared more favorable to teams batting or bowling first?
- Which player profiles received the most Player of the Match awards?
- How did India and Australia win their matches: by runs or by wickets?

## Tools and Technologies
- **Python** — analysis
- **Pandas** — data loading, cleaning, and manipulation
- **Matplotlib / Plotly** — data visualization
- **Excel** — initial data inspection and cleaning
- **MySQL** — SQL-based querying
- **Google Colab** — notebook environment

## Dataset
The project description refers to `World-Cup-2023-Schedule.csv`.

Place the original dataset in the `data/` directory. The dataset is not included in this repository package. Before publishing data, check its source and license/usage terms.

## Project Workflow

1. **Load and inspect data**
   - Read the CSV file with Pandas.
   - Inspect rows, columns, data types, and summary statistics.
2. **Clean and prepare data**
   - Check missing values and duplicates.
   - Correct data types and standardize formats.
   - Document any rows or values removed or transformed.
3. **Exploratory data analysis**
   - Analyze match-level top scorers and bowlers.
   - Compare venue and innings-related outcomes.
   - Analyze Player of the Match awards by player and profile.
   - Compare wins by runs and wickets.
4. **Visualize and communicate**
   - Use charts to explain the findings.
   - Summarize the most important observations.

## Reported Findings
The following findings are reproduced from the project brief and should be verified against the final notebook and source data before being treated as independently validated results:

- Daryl Mitchell was the best scorer in three matches.
- Adam Zampa was the best bowler in five matches.
- Wankhede Stadium was identified as the best venue for batting first.
- Ekana Stadium was identified as the best venue for bowling first.
- Travis Head and Mohammad Shami received three Player of the Match awards each.
- Batsmen and all-rounders were the most frequent Player of the Match winners, with 15 awards each.
- Australia's all-rounders received six Player of the Match awards; India's batsmen received five.
- Kolkata recorded three Player of the Match awards for all-rounders, while Bengaluru recorded three for batsmen.
- India won five matches by runs and five by wickets; Australia won four by runs and five by wickets.

## Repository Structure

```text
world-cup-2023-analysis/
├── data/
│   └── README.md
├── notebooks/
│   └── README.md
├── reports/
│   └── presentation_script.md
├── .gitignore
├── requirements.txt
└── README.md
```

Add your completed Jupyter/Colab notebook under `notebooks/` and any exported charts or report files under `reports/`.

## How to Run
1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Add the dataset to `data/`.
5. Open your notebook in Jupyter or Google Colab and update the dataset path if needed.

## Notes
This repository currently provides project documentation and a presentation script. Add the actual analysis notebook, SQL queries, dataset source/attribution, and generated visualizations before presenting it as a fully reproducible implementation.
