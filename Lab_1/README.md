# FATDA Lab 1 — Intro to Behavioral TV Data

Mykola Makieiev · KM-41

The [notebook](lab1.ipynb) describes the TV panel, compares weekday and weekend viewing, and measures program ratings, reach and frequency. It also compares networks by age and sex and includes the bonus sales pitch.

Run all cells in `lab1.ipynb` from top to bottom with internet access. The setup downloads dataset version 2 through KaggleHub.

Times are US Eastern; broadcast days run from 06:00 to 05:59. Person results use R and L records only. Daily weights are used for ratings and viewing minutes, and average monthly weights for reach and program frequency. All outputs are saved.

Dependencies: pandas, NumPy, Matplotlib, PyArrow and KaggleHub. The setup installs PyArrow and KaggleHub if needed. No helper file is required.
