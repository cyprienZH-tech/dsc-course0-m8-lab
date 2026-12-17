# Aviation Accident Analysis

## 1. Project Overview

This project analyzes historical aviation accident data to identify aircraft manufacturers and models associated with less severe accident outcomes.

The analysis is conducted from the perspective of an aviation insurance company seeking data-driven insights to support aircraft evaluation and risk assessment.

## 2. Business Problem

The client seeks to identify professionally built aircraft that exhibit:

- Low serious/fatal injury fractions.
- Low aircraft destruction rates.
- Favorable historical accident outcomes for small and large aircraft.

The client also wants to understand factors associated with aviation accident severity.

## 3. Datasets

| Dataset | Description |
|---|---|
| `AviationData.csv` | Original aviation dataset containing 88,889 records and 31 variables. |
| `USState_Codes.csv` | Supplementary geographical reference dataset. |
| `AviationData_Cleaned.csv` | Cleaned and transformed dataset used for exploratory data analysis. |

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## 5. Project Structure

```text
Aviation_Accident_Analysis/
├── data/
│   ├── AviationData.csv
│   ├── USState_Codes.csv
│   └── AviationData_Cleaned.csv
├── Aviation_Accidents_Cleaning.ipynb
├── Aviation_Accidents_Data_Analysis.ipynb
├── .gitignore
└── README.md
```

## 6. Methodology

### Business Understanding

- Identification of business objectives and stakeholders.
- Definition of analytical requirements and limitations.

### Data Cleaning

- Missing-value and data quality assessment.
- Filtering professionally built airplanes involved in accidents from 1983 onwards.
- Aircraft category imputation.
- Manufacturer and model standardization.
- Minimum sample-size filtering.
- Removal of columns with excessive missing information.

### Feature Engineering

The following derived variables were created:

| Variable | Description |
|---|---|
| `Total.Occupants` | Estimated number of occupants involved. |
| `Serious.Fatal.Injuries` | Combined serious and fatal injury counts. |
| `Serious.Fatal.Fraction` | Proportion of recorded occupants seriously or fatally injured. |
| `Destroyed` | Binary aircraft destruction indicator. |
| `Aircraft.Type` | Combined manufacturer and model identifier. |

### Exploratory Data Analysis

- Descriptive statistics.
- Manufacturer and model comparisons.
- Aircraft destruction analysis.
- Injury distribution analysis.
- Weather condition analysis.
- Flight phase analysis.

## 7. Key Findings

### Recommended Manufacturers for Further Evaluation

| Aircraft Group | Manufacturer | Mean Injury Fraction | Destruction Rate |
|---|---|---:|---:|
| Small | Aviat Aircraft Inc | 16.4% | 4.0% |
| Small | Maule | 17.8% | 9.8% |
| Small | Helio | 14.5% | 11.1% |
| Small | Waco | 16.0% | 10.8% |
| Large | McDonnell Douglas | 3.1% | 9.8% |
| Large | Embraer | 8.6% | 14.8% |
| Large | Boeing | 9.6% | 18.8% |

### Aircraft Models for Further Evaluation

| Small Aircraft | Large Aircraft |
|---|---|
| Grumman G164B | Boeing 757 |
| Diamond Aircraft DA 20 C1 | McDonnell Douglas MD-11 |
| Cessna 180C | Boeing 777 |
| Piper PA-18-180 | Boeing 767 |
| Maule MX-7-235 | |

These models were selected primarily based on their observed injury outcomes.

### Weather Conditions

| Safety Metric | IMC | VMC |
|---|---:|---:|
| Mean injury fraction | 68% | 22% |
| Aircraft destruction rate | 60% | 16% |

Recorded accidents under Instrument Meteorological Conditions exhibited considerably more severe outcomes than accidents under Visual Meteorological Conditions.

### Flight Phases

| Flight Phase | Mean Injury Fraction | Destruction Rate |
|---|---:|---:|
| Maneuvering | 51% | 46% |
| Climb | 44% | 44% |
| Landing | 3.5% | 4% |
| Taxi | 2% | 2% |

Maneuvering and climb exhibited the highest observed accident severity.

The weather and flight phase percentages are approximate values obtained from the visualizations.

## 8. Business Recommendations

- Evaluate aircraft using both injury and destruction metrics.
- Consider sample sizes and distributions alongside average outcomes.
- Give particular attention to meteorological conditions and flight phases during risk assessments.
- Strengthen operational safety procedures and appropriate pilot training.
- Verify aircraft availability and operational suitability before making final selection decisions.
- Obtain flight exposure data before establishing definitive safety rankings or insurance premiums.

## 9. Limitations

- The dataset does not contain the total number of flights performed by each aircraft type.
- Accident severity does not represent overall accident probability.
- Some observations contain missing information.
- Estimated occupant counts are used as a proxy for aircraft size.
- Some aircraft models have limited sample sizes.
- Potential naming inconsistencies may affect aircraft comparisons.
- Observed associations do not establish causation.
- Statistical significance has not been established through inferential statistical testing.

## 10. Reproducing the Analysis

1. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

2. Open and execute `Aviation_Accidents_Cleaning.ipynb`.
3. Verify that `AviationData_Cleaned.csv` has been generated.
4. Open and execute `Aviation_Accidents_Data_Analysis.ipynb`.
5. Review the visualizations, statistical findings, and business recommendations.

## 11. Conclusion

This project demonstrates how data cleaning, feature engineering, descriptive statistics, and exploratory data analysis can transform historical aviation accident records into actionable business insights.

The findings provide a preliminary foundation for aircraft evaluation and aviation insurance risk assessment.

## 12. Project Status

Completed — Descriptive Aviation Accident Analysis.