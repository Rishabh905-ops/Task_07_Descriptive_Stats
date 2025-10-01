Syracuse Women’s Lacrosse - Performance Analysis & Ethical Decision-Making
Project Overview

This repository contains the analysis of Syracuse Women’s Lacrosse performance data, focusing on identifying key areas for improvement. The analysis uses publicly available game stats to provide data-driven recommendations for enhancing team performance, particularly focusing on Player X. Ethical considerations, such as fairness, data privacy, and team dynamics, are integrated into the decision-making process to ensure that all recommendations are not only effective but also fair and transparent.

The primary objective of this project is to support the coaching staff with actionable insights, grounded in data, to improve overall team performance.

Key Components
1. Data Collection and Provenance

The data used for this analysis was collected from publicly available Syracuse Women’s Lacrosse game stats as of May 2025.

Key performance metrics include Shooting Percentage (SH%), Turnovers (TO), Assists, and Ground Ball Recovery.

2. Methods

Statistical Analysis: Descriptive statistics were used to examine player performance and identify patterns of strength and weakness, such as turnovers in the final quarter and shooting inefficiencies.

Uncertainty Quantification: Confidence intervals, bootstrap estimates, and cross-validation were employed to measure the reliability of findings.

Ethical Considerations: Fairness and bias in recommendations were addressed, ensuring that no player was disadvantaged by the decision-making process.

3. Recommendations

The project generates recommendations based on three risk levels:

Low Risk (Operational): Immediate actions that can be taken to reduce turnovers and improve shot selection.

Medium Risk (Investigatory): Further analysis on shot selection efficiency and involving secondary scorers.

High Risk (Strategic): Consideration of restructuring offensive strategies and Player X’s role in the long term.

Project Structure
├── analysis/
│   ├── scripts/
│   │   ├── data_preprocessing.py  # Data preprocessing script
│   │   ├── statistical_analysis.py  # Statistical analysis and uncertainty quantification
│   ├── results/
│   │   ├── performance_metrics.csv  # Key performance metrics output
│   │   ├── visualizations/
│   │   │   ├── turnovers_vs_wins.png  # Chart comparing turnovers in wins vs losses
│   │   │   ├── shooting_percentage.png  # Chart comparing shooting percentage in wins vs losses
├── prompts/
│   ├── 04_analysis_of_losses.txt  # LLM prompt for analyzing team losses
│   ├── 05_strategic_focus.txt  # LLM prompt for strategic focus areas
│   ├── 06_identify_game_changer.txt  # LLM prompt for identifying key players
│   ├── 07_final_recommendation.txt  # LLM prompt for final recommendations
├── README.md  # Project overview and instructions (this file)
└── LICENSE  # License information

How to Run the Analysis
Requirements

Python 3.x

Required libraries: pandas, matplotlib, scikit-learn, numpy

Install dependencies with:

pip install -r requirements.txt

Steps to Reproduce the Analysis

Clone the Repository:

Clone this repository to your local machine using:

git clone https://github.com/your-username/Task_07_Decision_Making.git


Prepare the Data:

Ensure you have the relevant CSV files containing player performance data. If not, refer to the publicly available data or dataset used in the project.

Run the Scripts:

Run the data preprocessing script to clean and format the dataset:

python analysis/scripts/data_preprocessing.py


Perform statistical analysis to generate the findings:

python analysis/scripts/statistical_analysis.py


View Results:

Check the results/ directory for the generated CSV files and visualizations.

LLM Prompts:

The prompts/ directory contains the exact prompts used with GPT-4o for generating player performance insights. These prompts can be reused or modified for additional analysis.

Ethical Considerations

This project takes ethical decision-making seriously. Key ethical considerations include:

Fairness: Ensuring that no player is unfairly disadvantaged, especially regarding over-reliance on one player (Player X).

Bias: Identifying any biases in the dataset or recommendations, ensuring equal opportunity for all players.

Data Privacy: Ensuring that no private player data is shared or misused throughout the analysis and reporting process.
