# Jubilant Pharmova Data Science & GenAI Assessment

This repository contains my solution for the Jubilant Pharmova Data Science & GenAI assessment. The project has two notebook-based assignments:

- **Assignment 1:** Soybean price analysis and forecasting using historical commodity prices.
- **Assignment 2:** Resume screening and skill-gap analysis using classical NLP methods.

The assessment brief is included as `Jubilant_Data_Science_Assessment_.pdf`.

## Project Structure

```text
.
|-- assignment1.ipynb                    # Soybean price EDA, modeling, and forecasting
|-- assignment2.ipynb                    # Resume screening and skill-gap analyzer
|-- Soyabean_price.xlsx                  # Commodity price dataset
|-- sample_resume_1.txt                  # Resume sample 1
|-- sample_resume_2.txt                  # Resume sample 2
|-- sample_resume_3.txt                  # Resume sample 3
|-- Jubilant_Data_Science_Assessment_.pdf # Assessment instructions
|-- requirements.txt                     # Python dependencies
`-- README.md
```

## Assignment 1: Price Analysis & Forecasting

The first notebook analyzes the `Soyabean_price.xlsx` dataset and builds a forecasting pipeline.

Main steps:

- Load and clean commodity price data.
- Handle missing/invalid values.
- Perform exploratory data analysis and trend visualization.
- Engineer lag and rolling-window features.
- Use chronological train-test splitting with the last 2 months as test data.
- Train and compare baseline and final models.
- Evaluate using MAE and RMSE.
- Forecast soybean prices for the next 3 months.
- Summarize business insights.

Notebook outputs show that the Random Forest model performed better than the Linear Regression baseline on the available split:

| Model | MAE | RMSE |
| --- | ---: | ---: |
| Linear Regression | 0.2264 | 0.2441 |
| Random Forest | 0.0203 | 0.0274 |

## Assignment 2: Resume Screening & Skill Gap Analyzer

The second notebook builds a simple resume analysis system using the provided text resumes.

Main steps:

- Load resume text files.
- Clean and preprocess text.
- Generate short summaries.
- Extract important skills using keyword and TF-IDF style logic.
- Compare resumes against essential skills: Python, SQL, Machine Learning, Communication, and Problem Solving.
- Identify missing skills.
- Generate improvement suggestions.

No paid APIs or cloud LLMs are used.

## Setup

Create a virtual environment if desired, then install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Then open:

```text
assignment1.ipynb
assignment2.ipynb
```

## Notes

- The notebooks are written to run from the project root directory.
- Keep `Soyabean_price.xlsx` and the sample resume text files in the same folder as the notebooks.
- Generated notebook checkpoints, cache files, and local virtual environments are ignored by Git.
