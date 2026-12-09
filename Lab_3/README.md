# FATDA Lab 3 — Millions of TVs, Who Is Watching?

Mykola Makieiev · KM-41

The [notebook](lab3.ipynb) checks a smart-TV feed, compares it with the panel and reference ratings, and explains what the data can show. It includes Tasks 1–5 and the VPVH bonus for viewers aged 25–54.

Run all cells in `lab3.ipynb` from top to bottom with internet access. The setup downloads dataset version 4 through KaggleHub.

The comparison covers broadcast days October 14–27, 2024, in US Eastern time (06:00–05:59). October 22 is flagged as a reporting problem; the notebook shows the original edited data without filling the gap.

Dependencies: pandas, NumPy, Matplotlib, PyArrow and KaggleHub. The setup installs PyArrow and KaggleHub if needed. ACR data are read in batches to save memory. No helper file is needed.

