# 🌾 Rainfall vs. Crop Yield Analysis in India

### Exploring the relationship between rainfall patterns and the yield of rice and wheat across Indian states (2000–2020).

##  Overview

Agriculture in India is heavily influenced by climatic conditions, with rainfall playing an important role in crop production. This project explores the relationship between rainfall patterns and the yield of two major food crops in India: **Rice and Wheat**.

Using historical rainfall and crop production data, this project investigates how variations in rainfall relate to crop yield across different Indian states over the period 2000–2020.

The analysis focuses on identifying patterns, exploring regional differences, and understanding whether changes in rainfall correspond to changes in agricultural productivity.

##  Objectives

- Analyse historical rainfall patterns across Indian states.
- Study the yield trends of rice and wheat between 2000 and 2020.
- Investigate the relationship between monsoon rainfall and rice yield.
- Examine the relationship between annual rainfall and wheat yield.
- Explore patterns and variations through data visualisation and correlation analysis.

##  Project Structure

```text
Rainfall-Crop-Yield-Analysis/
│
├── Crop_Yield_Analysis_India.ipynb
└── README.md
```

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |

##  Methodology

The project follows these major steps:

**1. Data Collection**
- Obtained historical crop production and rainfall datasets.
- Focused on rice and wheat production across Indian states.
- Considered data from 2000 to 2020.

**2. Data Cleaning and Preprocessing**
- Filtered the datasets to include the selected crops and years.
- Processed state-level information and rainfall subdivisions.
- Mapped geographical regions to enable comparison between rainfall and crop production data.
- Merged the datasets for further analysis.

**3. Crop Yield Calculation**

Crop yield was calculated using the formula:

\[
\text{Crop Yield} = \frac{\text{Crop Production}}{\text{Area Cultivated}}
\]

This allowed agricultural productivity to be compared independently of the total cultivated area.

**4. Exploratory Data Analysis (EDA)**
- Examined changes in rice and wheat yield over time.
- Explored rainfall patterns and their relationship with crop yield.
- Used visualisations to identify trends and possible relationships.

**5. Correlation Analysis**

Pearson correlation was used to examine the relationship between rainfall and crop yield.

##  Key Visualisations

The analysis includes:

- **Crop Yield Trends:** Visualising changes in crop yield over the years.
- **Rice Yield vs. Monsoon Rainfall:** A scatter plot with a trendline to explore the relationship between June–September rainfall and rice yield.

These visualisations help examine patterns that may not be immediately apparent from the raw datasets.

##  Key Findings

The correlation analysis produced the following values:

| Variables Compared | Pearson Correlation |
|---|---:|
| Monsoon Rainfall vs. Rice Yield | -0.1820 |
| Annual Rainfall vs. Wheat Yield | -0.4546* |

- The relationship between monsoon rainfall and rice yield showed a weak negative correlation in the analysed data.
- Annual rainfall and wheat yield showed a stronger negative correlation in the initial analysis.

**Note:** These correlations should not be interpreted as evidence that higher rainfall reduces crop yield. The analysis has geographical matching limitations, including duplicated
