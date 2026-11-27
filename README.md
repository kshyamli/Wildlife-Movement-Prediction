# Wildlife Movement Prediction and Analysis

A machine learning and geospatial analysis project focused on understanding wildlife movement patterns using GPS tracking data.

## Project Overview

Wildlife Movement Prediction aims to analyze geographical movement records of tracked animals and explore their movement patterns using data science and machine learning techniques.

The project processes GPS observations to calculate movement characteristics, visualize geographical routes, identify potential resting locations, and explore next-location prediction using a GRU-based deep learning model.

## Objectives

- Analyze GPS-based wildlife tracking data.
- Understand animal movement patterns over time.
- Calculate geographical distances, movement speeds, and bearings.
- Visualize animal movement routes on interactive maps.
- Identify potential resting or stopover locations using clustering.
- Explore next-location prediction using deep learning.

## Technologies Used

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow / Keras (GRU)
- **Geospatial Analysis:** Haversine Formula
- **Map Visualization:** Folium
- **Data Visualization:** Matplotlib

## Key Features

### 1. GPS Data Processing
Processes geographical tracking records, timestamps, and animal identifiers for movement analysis.

### 2. Movement Analysis
Calculates:
- Distance between consecutive GPS observations.
- Movement speed.
- Movement bearing.
- Time-based movement characteristics.

### 3. Interactive Route Visualization
Uses Folium to visualize wildlife movement routes and geographical tracking points.

### 4. Potential Stopover Detection
Uses DBSCAN clustering with geographical coordinates to identify potential resting or stopover locations.

### 5. Next-Location Prediction
Explores GRU-based sequence modelling to predict the next geographical location using historical movement observations.

### 6. Prediction Visualization
Provides visual comparison of actual and predicted geographical locations.

## Project Workflow

1. Load GPS tracking dataset.
2. Clean and preprocess geographical observations.
3. Sort observations chronologically by animal identifier.
4. Calculate movement-related features.
5. Visualize geographical movement patterns.
6. Apply DBSCAN clustering for potential stopover detection.
7. Prepare sequential data for GRU-based prediction.
8. Compare predicted locations with actual observations.

## Repository Structure

```text
Wildlife-Movement-Prediction/
│
├── Wildlife_Movement_Prediction.ipynb
├── README.md
└── requirements.txt
```

*The repository structure will be updated as additional source files and resources are added.*

## Dataset

The project uses GPS tracking observations containing geographical coordinates, timestamps, and animal identifiers.

Expected data fields include:
- `timestamp`
- `location-long`
- `location-lat`
- `tag-local-identifier`

Dataset availability and usage are subject to the original data provider's terms.

## Future Improvements

- Improve prediction accuracy through better model evaluation.
- Implement chronological train-test splitting to prevent data leakage.
- Evaluate predictions using geographical distance metrics.
- Add an interactive wildlife movement dashboard.
- Improve stopover detection and anomaly identification.
- Support multiple animal tracking datasets.

## Academic Project

**Project:** Wildlife Movement Prediction and Analysis  
**Domain:** Machine Learning, Deep Learning and Geospatial Data Analysis  
**Purpose:** Academic project and exploration of data-driven wildlife movement analysis.

---

**Note:** Model performance and prediction accuracy should be reported only after proper experimental evaluation. This repository documents the project methodology and implementation, not a claim of scientifically validated prediction accuracy.
