# Projects
# Greater Manchester STATS19 Road Collision & Casualty Pipeline
# Overview
A reproducible Python data workflow for inspecting, cleaning, and integrating linked UK STATS19 road collision tables (`accidents.csv`, `vehicles.csv`, and `casualties.csv`) for Greater Manchester via `AccidentIndex`. It verifies table grain, handles missing or unknown codes, and supports exploratory analysis and modeling around injury severity (`Casualty_Severity`).


# Dataset & Grain
- **Source / Format:** Greater Manchester STATS19 CSV datasets (`accidents.csv`, `vehicles.csv`, `casualties.csv`), linked on `AccidentIndex`.
- **Unit of Analysis (Grain):** Casualty-level when joined to `casualties.csv` (one row per injured person/casualty; multiple rows can share the same `AccidentIndex`), accident-level in `accidents.csv`, and vehicle-level in     `vehicles.csv`.
- **Key Columns & Identifiers:** Join key `AccidentIndex`, primary analytical target `Casualty_Severity` (alongside road/environment context, vehicle/crash mechanics, and casualty/protection attributes).
- **Data Notes:** Raw CSV files are kept local/in Google Drive rather than committed directly if large or governed by dataset terms; update file paths in the notebook/script to point to your local or Drive copy.

# Workflow & Methodology
1. **Grain & Join Verification:** Checked row counts, key uniqueness, and many-to-one/many-to-many risks when linking `accidents.csv`, `vehicles.csv`, and `casualties.csv` via `AccidentIndex`.
2. **Data Cleaning & Code Auditing:** Identified sentinel/missing/unknown codes across categorical and numeric fields so unknown values are not mistaken for valid categories.
3. **Exploratory Analysis & Modeling:** Examined severity patterns across road/environment context, vehicle/crash mechanics, and people/protection factors, and structured reproducible modeling steps around      `Casualty_Severity`.

# Key Findings & Results
- Joining `accidents.csv`, `vehicles.csv`, and `casualties.csv` on `AccidentIndex` changes row grain, making explicit grain checks essential before aggregating or modeling `Casualty_Severity`.
- STATS19 fields contain explicit missing/unknown codes that require deliberate handling during cleaning and feature preparation.
- *(Add 1–2 specific numbers or model/EDA takeaways from your notebook once you run your final cells.)*

# Key Findings & Results
- Verified table relationships and grain across `accidents.csv`, `vehicles.csv`, and `casualties.csv` using `AccidentIndex` prior to analysis.
- Identified and standardized missing/unknown code representations so data cleaning steps remain transparent and repeatable.
- Established a structured `Casualty_Severity` analysis workflow ready for deeper feature exploration and model evaluation.

- 
 # Project Structure
greater-manchester-stats19-pipeline/
├── Data-assignment-personal.ipynb   # Main Google Colab / Jupyter workflow
├── requirements.txt                # Python dependencies (pandas, numpy, scikit-learn)
└── README.md
