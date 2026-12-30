# Stock Revenue Dashboard

An educational data science notebook that brings together historical share prices and quarterly revenue figures for **Tesla (TSLA)** and **GameStop (GME)**.

## Overview

The notebook demonstrates an end-to-end data analysis workflow:

- Retrieve historical stock prices with `yfinance`.
- Extract quarterly revenue tables using Requests and Beautiful Soup.
- Prepare and explore the data using pandas.
- Visualize share price and revenue in interactive Plotly figures.

## Technologies

Python · Jupyter Notebook · pandas · yfinance · Beautiful Soup · Plotly

## Explore the notebook

[Open the analysis notebook](Final%20Assignment-v2.ipynb)

## Run locally

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/maksmykha/Analyzing-Historical-Stock-Revenue-Data-and-Building-a-Dashboard.git
cd Analyzing-Historical-Stock-Revenue-Data-and-Building-a-Dashboard
python -m venv .venv
```

Activate the environment for your operating system, then install the notebook dependencies:

```bash
python -m pip install jupyter pandas yfinance requests beautifulsoup4 html5lib plotly nbformat
jupyter notebook
```

Open `Final Assignment-v2.ipynb` and execute the cells in order. The notebook requires internet access to retrieve its data. Historical data, websites and library behavior may change, so fresh results can differ from the saved outputs.

## Learning context

This repository contains my work on an IBM Skills Network course assignment, not a production financial application. The original course materials and attribution are preserved in the notebook.
