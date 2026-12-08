# FATDA Lab 3 — Millions of TVs, Who Is Watching?

Mykola Makieiev · KM-41

The [notebook](lab3.ipynb) checks a smart-TV feed, compares it with the panel and reference ratings, and explains what the data can show. It includes Tasks 1–5 and the VPVH bonus for viewers aged 25–54.

1. Open the notebook in Google Colab, or import it into Kaggle as a Python notebook.
2. Enable internet access and run all cells from the top. The setup downloads the [course dataset, version 4](https://www.kaggle.com/datasets/shkarupylomaxim/adtech-lab1-tv-panel/versions/4) through KaggleHub.
3. Read the tables, plots and answers under each task. All outputs from a full run are saved in the notebook.

The comparison covers broadcast days October 14–27, 2024, in US Eastern time (06:00–05:59). October 22 is flagged as a reporting problem; the notebook shows the original edited data without filling the gap.

Dependencies: pandas, NumPy, Matplotlib, PyArrow and KaggleHub. The setup installs PyArrow and KaggleHub if needed. ACR data are read in batches to save memory. No helper file is needed.

Keep this README and the notebook together in `Lab_3/` in the course repository. The data are downloaded at runtime and should not be uploaded to GitHub.
