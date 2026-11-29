# Data

The notebook downloads source data from RIVM Luchtmeetnet and KNMI when they are not available locally.

Expected raw filenames:
- `2024_NO2.csv`
- `2025_NO2.csv`
- `2024_PM25.csv`
- `2025_PM25.csv`
- `etmgeg_260.txt`

Raw and processed files are excluded from Git because the original RIVM CSVs are large. Do not edit the source files manually. The notebook creates filtered cache files under `data/processed/`.
