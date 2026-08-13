# Global-Terrorism
# Global Terrorism Analysis

## Overview

This project analyzes and visualizes data from the **Global Terrorism Database (GTD)** to explore patterns in terrorist attacks across different countries, regions, time periods, attack types, weapons, targets, and organizations.

The project uses **R** and focuses primarily on data cleaning, transformation, exploratory analysis, and geographical visualization.

## Objectives

* Explore global terrorism patterns over time
* Analyze attacks by country and region
* Study different attack and weapon types
* Analyze common targets of terrorist attacks
* Examine casualties and fatalities
* Identify the most active terrorist organizations
* Visualize attack locations geographically
* Analyze fatality patterns among the most active groups

## Dataset

The project uses the **Global Terrorism Database (GTD)**. The original dataset contains **181,691 records and 135 columns**.
For the analysis, relevant variables were selected covering:

* Date and time
* Geographic coordinates
* Number of perpetrators
* Deaths and injuries
* Property damage
* Ransom amounts
* Country and region
* Attack type
* Weapon type
* Target type
* Terrorist organization

After feature selection, the dataset was reduced to **22 columns and 181,691 records** before filtering.

## Data Cleaning & Preparation

The project includes several preprocessing steps:

* Selected relevant columns from the original dataset
* Renamed variables for easier interpretation
* Standardized attack, weapon, target, country, and organization names
* Converted categorical variables into factors
* Filtered the analysis to the period **2007–2017**
* Removed records where the event was marked as doubtful
* Handled missing and invalid numerical values
* Converted relevant variables to appropriate data types
* Created a unified date variable from year, month, and day
* Encoded property damage levels as High, Medium, Low, or Unknown

After filtering, the dataset contained **83,606 records and 22 columns**, later expanded to 23 columns after creating the date variable.

## Exploratory Data Analysis

The analysis explores terrorism data across multiple dimensions, including:

### Temporal Analysis

* Yearly attack patterns
* Monthly activity
* Date-based trends
* Fatalities over time

### Geographic Analysis

* Countries and regions affected
* Attack locations using latitude and longitude
* Geographic distribution of attacks

### Attack Analysis

* Attack types
* Weapon types
* Target categories
* Property damage
* Casualties and fatalities

### Organization Analysis

The project identifies the **five most active terrorist organizations** and analyzes their attack locations and fatality distributions over time.

## Visualization

The project uses a variety of visualizations to communicate patterns in the dataset, including:

* Bar charts
* Time-series plots
* Categorical comparisons
* Geographic maps
* Scatter/point maps
* Stacked area charts
* Fatality distribution visualizations

The geographic analysis includes a world map showing attack locations associated with the five most active groups.

## Technologies Used

* R
* Tidyverse
* ggplot2
* dplyr
* tidyr
* GGally
* rworldmap
* ggrepel
* mapproj
* lubridate

These packages are used for data manipulation, visualization, geographical mapping, and analysis.

## Project Structure

```text
Global-Terrorism-Analysis/
│
├── Global Terrorism.ipynb
└── README.md
```

## Key Takeaways

This project demonstrates how a large real-world dataset can be transformed into a structured analytical dataset and explored through statistical and geographical visualizations.

The analysis provides a way to examine **when, where, how, and against whom terrorist attacks occurred**, while also studying the organizations associated with the highest levels of activity and fatalities.

## Data Source

Global Terrorism Database (GTD), maintained by the National Consortium for the Study of Terrorism and Responses to Terrorism (START), University of Maryland. The notebook also references the GTD Codebook and the Kaggle-hosted dataset.

## Author

**Anish Jain**
