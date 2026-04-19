# 🏢 Room Occupancy Analysis Pipeline

A data quality analysis pipeline built in Python using Jupyter Notebook that processes real-time room sensor data to help building managers make smarter space decisions.

## 🔍 What it does
- Loads room sensor data (CSV or manual input)
- Detects and handles missing values caused by inactive sensors
- Calculates occupancy rate for every room
- Flags rooms as Overcrowded, Normal, or Inactive
- Visualizes occupancy data with charts
- Predicts room status using a Machine Learning model (Decision Tree)

## 🛠️ Tech Stack
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 💡 Real World Use Case
This pipeline automates the entire data quality check process for room sensor data. Instead of manually checking hundreds of rooms, just drop in a new CSV and run the notebook — clean data, charts, and flagged rooms in seconds.

## 🚀 How to Run
1. Clone the repo
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open `occupancyAnalysis.ipynb` in Jupyter Notebook
4. Run all cells: `Kernel → Restart & Run All`
