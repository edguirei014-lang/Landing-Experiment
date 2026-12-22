# Landing Experiment – Sprint 9

This repository contains the analysis carried out during Sprint 9 for an A/B experiment.

## Objective

The objective of this project is to evaluate an A/B experiment conducted on a landing page—with versions A and B—to support a data-driven business decision.

## Datasets Used

*`anding_experiment.csv`: It contains information on users exposed to two versions of a landing page as part of an A/B test. It includes region, device, traffic source, user type, conversion, and spend.

## Analysis Stages

### 1. Load and validate the data

The dataset was loading with `pandas`, and the structure of the file was reviewed using:

- `.head()`
- `.info()`

This helped identify columns, data types, number of records, and potential initial issues.

### 2. Compare the average spend per user (page A vs. B)

Evaluate whether there are statistically significant differences in the average spend of users who converted into customers between page A and page B, in order to identify which version generates greater economic value for the business.

A t-test was performed between both groups.

### 3. Compare the conversion rate between page A and page B

An assessment is conducted to determine whether there are statistically significant differences in the conversion rate between page A and page B, with the goal of identifying which version generates a higher number of converted users.

obtain the number of converted users per page and the total number of users per page.

Get the conversion rate of both pages.

### 4. Review the relationship between the traffic source and conversion

Identify which channels generate the most conversions.

A chi-square test was performed.

### 5. Examine the relationship between user type and conversion

Analyze whether there is a statistically significant association between user type and conversion.

A chi-square test was performed.

### 6. Visualize the results for categorical variables

The relationship between categorical variables is explored visually.

Creation of graffics with visual help.

### 7. Executive Insight for Stakeholders

The findings from the A/B test analysis are translated into actionable business conclusions.

## 📂 Repository Contents

- `notebooks/S9 Version_Student_Proyecto_Landing_Experiment.ipynb`
  → Main notebook with data cleaning, EDA, distributions, outliers, and conclusions.

## ▶ How to Open the Notebook on GitHub

1. Open the `.ipynb` file on GitHub
2. Click **Open in Colab**

## 📘 How to Reproduce the Analysis

1. Open `notebooks/S9 Version_Student_Proyecto_Landing_Experiment.ipynb`
2. Run the cells in order
3. The notebook automatically loads the dataset from `/data/` or from a public link (as applicable)

## 🧠 Analysis Goals
Evaluate an A/B experiment conducted on a landing page—with versions A and B—to support a data-driven business decision.
