# FATDA Lab 5 — Did It Work?

Mykola Makieiev · KM-41

The [notebook](lab5.ipynb) measures Kestrel's linear and CTV campaign, compares site response with lost-bid controls, and checks lift by app, novelty and search referrals. It includes Tasks 1–5, a CMO chart and memo, and the linear-control bonus.

Run all cells in `lab5.ipynb` from top to bottom with internet access. The setup downloads version 3 of the `adtech-lab4-tv-audiences` dataset through KaggleHub.

Linear spot times are US Eastern and are converted to UTC. The visit window is October 14, 2024 at 10:00 UTC to November 11 at 11:00 UTC, with the end excluded. CTV impressions and spending are scaled by 150; household tests use the sample. The novelty section also checks homes with complete 21-day follow-up.

Dependencies: pandas, NumPy, Matplotlib, SciPy, PyArrow and KaggleHub. Missing SciPy, PyArrow and KaggleHub packages are installed by the setup. No helper file is required. All outputs are saved.
