# Airline Safety Analysis
By John Karanja Njoki, Moringa School Data Science (Summative Lab: Jet Airline Safety)

## Business problem
An airline and airplane insurer wants to know which makes and models are safest **when an accident happens**, meaning:
- people on board are rarely killed or seriously injured
- the airplane is rarely destroyed

The client only wants professional builds that could still be flying (1983 onwards), with separate advice for small and large airplanes, and wants to know which conditions affect safety.

## Data
Aviation accident records (`data/AviationData.csv`): 88,889 rows, 31 columns, with events up to December 2022.

## Data cleaning
Notebook: [Aviation_Accidents_Cleaning.ipynb](Aviation_Accidents_Cleaning.ipynb)

| Step | What I did | Rows left |
|---|---|---|
| Load | Read the CSV with `encoding="latin-1"` | 88,889 |
| Filter | Events from 1983 onwards | 85,289 |
| Filter | Professional builds only | 76,960 |
| Filter | Airplanes only, inferring missing categories from the same make and model | 60,741 |
| Injuries | Removed records with no injury counts or nobody on board | 59,670 |
| Make | Standardised and merged names, kept makes with 50+ records | 56,377 |
| Model | Removed missing models, created `Plane.Type` (make and model) | 56,364 |

New columns:
- `Total.On.Board` = fatal + serious + minor + uninjured (a blank counts as zero if another count is recorded)
- `Fatal.Serious.Fraction` = (fatal + serious) / total on board
- `Destroyed` = 1 if destroyed, 0 if not, missing if unknown

I also cleaned engine type, weather, number of engines, purpose and phase of flight, and dropped columns more than 50% empty. The result is saved to `data/AviationData_cleaned.csv`.

## Analysis
Notebook: [Aviation_Accidents_Data_Analysis.ipynb](Aviation_Accidents_Data_Analysis.ipynb)

- **Small vs large:** a plane type whose median number on board is over 20 is large; the rest are small.
- Used `groupby` to get mean injury and destruction rates by make and plane type.
- Only compared groups with at least 10 records.

### Large airplane models
![Large models](images/large_models.png)

| Model | Mean injury | Destroyed | Records |
|---|---|---|---|
| McDonnell Douglas MD-83 | 0.1% | 7.7% | 19 |
| McDonnell Douglas MD-80 | 0.1% | 0.0% | 16 |
| Boeing 717-200 | 0.1% | 0.0% | 15 |

### Small airplane models
![Small models](images/small_models.png)

| Model | Mean injury | Destroyed | Records |
|---|---|---|---|
| Grumman G164B | 0.0% | 6.2% | 16 |
| Maule MX-7-235 | 2.9% | 0.0% | 17 |
| Maule M-4 | 5.6% | 5.6% | 18 |

### Destruction rate by make
![Destruction by make](images/destroyed_by_make.png)

McDonnell Douglas (6.5%) and Bombardier (5.5%) are low among large makes, and Maule (8.8%) is a well-supported small make.

### Factor 1: Weather
![Weather](images/weather.png)

In poor visibility (IMC) the mean injury rate was 66%, against 22% in clear conditions (VMC). Airplanes were destroyed in 59% of IMC accidents and 16% of VMC accidents.

### Factor 2: Phase of flight
![Phase of flight](images/phase.png)

Manoeuvring (52% injury rate, 46% destroyed) and climb (41%, 43%) were the most severe phases. Landing (4%) and taxiing (2%) were the mildest.

## Recommendations
- **Large airplanes:** McDonnell Douglas, including the MD-80 series, has low injury and destruction rates across a good sample.
- **Small airplanes:** Maule is the best-supported choice. The G164B is mainly agricultural, so it may not suit passenger use.
- **Weather:** check that operators flying in IMC have instrument-trained pilots and equipped aircraft.
- **Phase of flight:** look closely at operators whose work involves a lot of manoeuvring.

## Limitations
- The data covers accidents only, so these are not risks per flight.
- Many models have only 10–20 records, so their results could be due to chance.
- Small/large is estimated from people recorded on board, not seat counts.
- Phase of flight is missing for about 30% of records.
- These are associations, not proof of cause.

## Repository structure
```
├── Aviation_Accidents_Cleaning.ipynb
├── Aviation_Accidents_Data_Analysis.ipynb
├── data/
│   ├── AviationData.csv
│   └── AviationData_cleaned.csv
├── images/
└── README.md
```
