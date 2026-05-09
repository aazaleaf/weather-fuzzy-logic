# ⛅ Weather Suitability Prediction using Fuzzy Logic

This project builds a **Fuzzy Inference System (FIS)** from scratch (without relying on instant fuzzy libraries) to predict weather suitability for outdoor activities. It evaluates weather conditions based on two main inputs: **Temperature** and **Wind Speed**, outputting a suitability score from 0 to 100. 

The core focus of this study is to implement and compare two defuzzification methods: **Sugeno (Zero-Order)** and **Mamdani (Centroid)**, to analyze their performance and consistency on real-world data.

## Dataset
The project uses the **Weather Dataset** containing hourly weather records for the year 2012 (8,784 rows).
* **Source:** [Kaggle - Weather Dataset for Data Analytics](https://www.kaggle.com/datasets/chandanchaudhari/weather-dataset-for-data-analytics)
* **Input Variables:** `Temp_C` (Temperature in °C) and `Wind Speed_km/h` (Wind Speed in km/h).

## Methodology
* **Data-Driven Fuzzification:** Membership function boundaries (Shoulder-Trapezoidal) were calculated dynamically using data quartiles (Q1, Median, Q3) to ensure a realistic representation of the data distribution.
* **Linguistic Variables:**
  * **Temperature:** *Dingin* (Cold), *Hangat* (Warm), *Panas* (Hot)
  * **Wind Speed:** *Lambat* (Slow), *Sedang* (Moderate), *Cepat* (Fast)
* **Rule Base:** A 3x3 matrix creating 9 inference rules using MIN (AND) and MAX (OR) operators.
* **Defuzzification:**
  * **Sugeno:** Calculates the weighted average of constant consequents.
  * **Mamdani:** Calculates the centroid of aggregated output fuzzy sets.

## Key Findings
1. **High Consistency:** Both methods yield highly correlated suitability scores (**r = 0.994**), proving that both are reliable for ranking weather conditions.
2. **Methodological Differences:** Sugeno is computationally lighter and produces a smoother weighted average. In contrast, Mamdani's centroid approach respects the geometric shape of the output sets, leading to a slightly different absolute score distribution but maintaining the same logical ranking.

## Technologies Used
* **Python 3**
* **Pandas** (Data manipulation)
* **NumPy** (Mathematical operations & fuzzy logic implementation)
* **Matplotlib** (Data visualization & membership function plotting)

## How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/aazaleaf/weather-fuzzy-logic.git](https://github.com/aazaleaf/weather-fuzzy-logic.git)