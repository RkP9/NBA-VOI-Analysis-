# NBA Value Optimization Analysis (2024-2025)

### *Identifying "Moneyball" Candidates using Data Science & ROI Metrics*

## Project Overview
In professional sports, salary cap management is as crucial as on-court performance. This project applies **Moneyball** principles to the 2024-2025 NBA season to identify which players provide the highest Return on Investment (ROI).

By merging granular game-log performance data with financial contract data, I developed a proprietary metric called the **Value Optimization Index (VOI)**. This metric pinpoints underpaid "hidden gems" and overpaid "salary anchors," providing insights for decision-making.

---

## Tech Stack
* **Language:** Python 3.10+
* **Libraries:** Pandas (Data Engineering), NumPy (Math), Plotly/Matplotlib (Visualization)
* **BI Tool:** Tableau (Interactive Dashboarding)

---

## Methodology & Metrics

### 1. The Data Pipeline
* **Source 1:** NBA Player Game Logs (2024-25) via Kaggle. (https://www.kaggle.com/datasets/eduardopalmieri/nba-player-stats-season-2425)
* **Source 2:** NBA Player Contracts/Salaries (2024-25) via External CSV.
* **ETL Process:**
    * **Cleaning:** Used Regex to strip currency symbols (`$`, `,`) from financial data.
    * **Aggregation:** Transformed 20,000+ game rows into single-season player totals using `groupby` operations.
    * **Merging:** Performed an Inner Join on 'Player Name' to unify performance and financial datasets.

### 2. Feature Engineering (The Custom Metrics)

#### A. Efficiency Rating ($E_{Rating}$)
A per-minute measure of player impact. Instead of using raw points, I utilized **Game Score (GmSc)**—a holistic metric that accounts for offensive production (PTS, AST) and efficiency (TOV, PF, Missed Shots).

$$E_{Rating} = \frac{\sum \text{Game Score}}{\sum \text{Minutes Played}}$$

*Why normalize by minutes?* This allows us to fairly compare high-impact bench players against starters.

#### B. Value Optimization Index ($VOI$)
The core ROI metric of this project. It measures the "Efficiency Units" delivered per Million Dollars spent.

$$VOI = \frac{E_{Rating}}{\text{Salary (in Millions USD)}}$$

* **Interpretation:** A VOI of **5.0** means the player provides 5 units of efficiency for every $1M paid (Excellent Value). A VOI of **0.5** indicates poor return on investment.

---

## Key Visualizations

### 1. The "Value Quadrants" (Python/Seaborn)
A scatter plot analyzing the relationship between Salary and Efficiency.
* **X-Axis (Log Scale):** Salary (Logarithmic scale used to normalize the massive gap between \$1M and \$50M contracts).
* **Y-Axis:** Efficiency Rating.
* **Insight:** Players in the **Top-Left** (Green/Yellow) are the "Value Kings"—high production, low cost.

<img width="1522" height="450" alt="image" src="https://github.com/user-attachments/assets/2f90dfa6-4804-45f3-b65a-61b91c61e00d" />


### 2. Interactive Dashboard (Tableau)
I built a fully interactive dashboard to allow scouts to filter by "Value Gems."
* **Feature:** Clicking on a cluster in the scatter plot dynamically updates the "Top 10" list.
* **Calibration:** Adjusted size ranges to ensure role players remain visible against outlier data.

<img width="1854" height="922" alt="image" src="https://github.com/user-attachments/assets/04cf2861-c96b-4ffb-ab86-c44074d2a2e7" />

---

## Key Findings
1.  **The Rookie Scale Advantage:** The highest VOI scores are consistently held by players on Rookie Contracts or Two-Way deals (e.g., players earning <$2M).
2.  **Diminishing Returns:** Supermax players (>$40M) rarely achieve a VOI above 1.0, indicating that while they are essential for winning, they are mathematically "inefficient" assets relative to cost.
3.  **Outlier Detection:** Identified players like **Brandon Williams** who are performing at a Starter level while being paid a Reserve salary.


---

## Future Improvements
* **Positional Z-Scores:** Normalize $E_{Rating}$ by position (e.g., comparing Centers only to Centers) to remove positional bias.
* **Predictive Modeling:** Use Random Forest Regressors to predict "Expected Salary" based on stats and identify contract anomalies.
* **Clustering:** Use K-Means to group players into archetypes (e.g., "3-and-D", "Ball Dominant Scorer") before calculating VOI.
