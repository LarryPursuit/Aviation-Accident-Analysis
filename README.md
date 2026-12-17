# Aviation Accident Analysis

Which airplanes protect their passengers best, and are least likely to be destroyed, when an accident happens?

This project analyzes aviation accident records from 1983 to 2022 for an airline and airplane insurer. It recommends makes and models for small and large airplanes, and looks at how weather, engine type, and phase of flight relate to the severity of an accident.

## Key Results

| Group | Recommended makes | Recommended plane types |
|---|---|---|
| **Small** (fewer than 20 people) | Maule, Cub Crafters, Aviat | Cessna 180, Cessna 172S, Aviat A-1B |
| **Large** (20 or more people) | Boeing, Bombardier, Airbus | Boeing 777, Boeing 737-700, Boeing 757 |

- **Weather is the strongest factor.** In poor visibility, the share of people killed or seriously injured is about three times higher for small airplanes and four times higher for large ones.
- **The Boeing 737-200 is a type to avoid.** 27.5% were destroyed, compared with 6.4% of all large airplanes.

## Business Problem

The client wants to know which aircraft have low rates of total destruction and a low likelihood of fatal or serious injuries in the event of an accident. The analysis follows the client's requirements:

- Airplanes only, and professional builds only
- Events from 1983 onwards, based on a 40-year maximum aircraft lifetime
- Separate recommendations for small and large airplanes
- Enough records behind every comparison to support the claim

## Data

The data comes from the National Transportation Safety Board (NTSB) aviation accident database, [published on Kaggle](https://www.kaggle.com/datasets/mos3santos/acidentes-de-aviao-at-2023). It has 88,889 records and 31 columns. After cleaning, 62,522 records remain.

**Main cleaning steps**

- **Missing aircraft categories:** about 64% of records had no category. Blanks were filled in as airplanes when the make and model clearly identified one. On records with a known category, this method was right at least 99.6% of the time.
- **Makes and models:** combined different spellings of the same name, such as `Cirrus Design Corp` and `CIRRUS`, and kept makes with at least 50 records.
- **Placeholders:** converted values such as `Unknown` and `UNK` to missing values.

**Measures created**

| Column | Meaning |
|---|---|
| `Total.Passengers` | Estimated number of people on board, including crew |
| `Fatal.Serious.Fraction` | Share of people on board who were killed or seriously injured (0 to 1) |
| `Is.Destroyed` | 1 if the aircraft was destroyed, 0 if not |
| `Plane.Type` | Make and model combined, used to identify each type of airplane |

## Analysis

### Safest makes

![Bar charts of the makes with the lowest injury fractions, for small and large airplanes](images/injury_fraction_by_make.png)

![Bar charts of the makes with the lowest destruction rates, for small and large airplanes](images/destruction_rate_by_make.png)

| Group | Make | Records | Injury fraction | Destroyed |
|---|---|---|---|---|
| Small | Maule | 571 | 0.155 | 9.3% |
| Small | Cub Crafters | 71 | 0.134 | 0% |
| Small | Aviat | 230 | 0.202 | 7.0% |
| | *Average of all small airplanes* | | *0.275* | *21.1%* |
| Large | Boeing | 1,613 | 0.064 | 5.7% |
| Large | Bombardier | 106 | 0.055 | 4.3% |
| Large | Airbus | 277 | 0.072 | 6.2% |
| | *Average of all large airplanes* | | *0.067* | *6.4%* |

Waco and McDonnell Douglas had the lowest injury fractions in their groups. They are not recommended because most of their airplanes are vintage or leaving service.

### Safest plane types

![Bar charts of the plane types with the lowest injury fractions, for small and large airplanes](images/injury_fraction_by_type_robust.png)

Recommendations use plane types with at least 30 records, because some types with only 10 to 15 records look perfect by chance.

| Group | Plane type | Records | Injury fraction | Destroyed |
|---|---|---|---|---|
| Small | Cessna 180 | 595 | 0.111 | 7.8% |
| Small | Cessna 172S | 372 | 0.167 | 6.7% |
| Small | Aviat A-1B | 68 | 0.147 | 1.5% |
| Large | Boeing 777 | 47 | 0.021 | 1.2% |
| Large | Boeing 737-700 (listed as 737-7H4) | 34 | 0.035 | 0% |
| Large | Boeing 757 | 36 | 0.057 | 2.0% |

The results for the three small types and the Boeing 777 are clearly better than their group averages. The Boeing 737-700 and 757 are promising, but their samples are too small to be certain.

### Factors that affect severity

**Weather.** Accidents in poor visibility (IMC) are far more severe than those in clear conditions (VMC). Among small airplanes, this holds in every phase of flight compared except taxiing.

![Bar charts comparing injury fractions and destruction rates in clear and poor visibility](images/weather_condition.png)

**Engine type.** Large turboprops have about three times the injury fraction of large turbofans (0.113 and 0.035). For small airplanes, the differences are less clear once minor incidents are left out.

![Bar charts comparing injury fractions and destruction rates by engine type](images/engine_type.png)

**Phase of flight.** For small airplanes, landing accidents are the most common but mild (0.035). Maneuvering accidents are the most severe (0.532).

![Bar charts comparing injury fractions and destruction rates by phase of flight](images/phase_of_flight.png)

## Limitations

- **Severity, not likelihood.** The data only includes flights that had an accident or incident, so it cannot show how often each airplane crashes.
- **Small and large airplanes should not be compared directly.** About 56% of the large-airplane records are minor incidents, compared with 2% for small airplanes.
- **Missing data.** Damage is not recorded for 38% of large-airplane accidents, and phase of flight is not recorded from 2010 onwards.
- **Averages can depend on a few events.** One accident accounts for nearly all of the Boeing 777's injury fraction.
- **Association, not cause.** Pilot experience, aircraft age, and type of use could explain part of the differences.

## Next Steps

1. Add flight hours for each plane type, so the client can compare how likely an accident is as well as how severe.
2. Combine the remaining variations of the same model, such as `737-300` and `B737-300`, to get larger samples.
3. Compare airplanes with similar ages and uses.

## Repository Structure

```
├── Aviation_Accidents_Cleaning.ipynb        # Part 1: cleaning and new measures
├── Aviation_Accidents_Data_Analysis.ipynb   # Part 2: analysis, charts, and findings
├── data/
│   ├── AviationData.csv                     # Original data
│   ├── aviation_data_cleaned.csv            # Output of the cleaning notebook
│   └── USState_Codes.csv                    # State codes (not used in this analysis)
├── images/                                  # Charts saved by the analysis notebook
└── README.md
```

## How to Run

1. Install the libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

2. Run `Aviation_Accidents_Cleaning.ipynb` to create the cleaned data file.
3. Run `Aviation_Accidents_Data_Analysis.ipynb` to reproduce the charts and tables.
