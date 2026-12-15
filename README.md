<div align="center">

# 📈 Complete Stock Price Analyzer (Python)

### *"Enter a symbol. Pick a date range. See the trend."* ✨🚀📊

An interactive, command-line style stock analysis tool built in a Jupyter/Colab notebook. Enter any stock ticker, pick a date range, and instantly get **live price details** plus a **trend chart with 7-day and 30-day moving averages**.



🛠️ ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![yfinance](https://img.shields.io/badge/yfinance-6001D2?style=for-the-badge&logo=yahoo&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)


![Executive Overview](Stock-price-analyzer/output.png)  

</div>

---


## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Features](#-features)
3. [Tech Stack](#-tech-stack)
4. [Project Structure](#-project-structure)
5. [How It Works (Step by Step)](#-how-it-works-step-by-step)
6. [Sample Output](#-sample-output)
7. [Key Insights from the Sample](#-key-insights-from-the-sample)
8. [How to Run](#-how-to-run)
9. [Known Issues \& Limitations](#-known-issues--limitations)
10. [Future Improvements](#-future-improvements)
11. [Author](#-author)

\---

## 🎯 Project Overview

Retail investors and students often want a quick way to see *how a stock has behaved* without opening a trading platform. This project solves that by:

* Fetching **real market data** from Yahoo Finance
* Showing the **current price and daily change**
* Smoothing price noise with **moving averages** to reveal the underlying trend

It works for any ticker supported by Yahoo Finance, including Indian stocks (`.NS` for NSE, `.BO` for BSE) and US stocks (e.g. `AAPL`, `TSLA`).

\---

## ✨ Features

* 🔁 Runs in a loop, so you can analyze many stocks in one session
* 🏢 Shows company name, current price, currency and daily change (absolute and %)
* 📅 Custom date range selection
* 📊 Chart of daily closing price with **7-day MA** and **30-day MA**
* 🛡️ Basic error handling for invalid symbols or network problems
* 🚪 Type `Quit` any time to exit

\---

## 🧰 Tech Stack

|Library|Purpose|
|-|-|
|`yfinance`|Download live and historical market data from Yahoo Finance|
|`pandas`|Data handling and rolling-window calculations|
|`matplotlib`|Plotting the price and moving-average chart|
|`numpy`, `seaborn`|Imported for analysis and styling (not used in the current version)|

\---

## 📁 Project Structure

```
📦 stock-price-analyzer
 ┣ 📓 Day\\\_11\\\_12\\\_Stock\\\_Price\\\_Analyzer.ipynb   # Main notebook
 ┣ 📂 images
 ┃ ┗ 🖼️ output.png                           # Sample output screenshot
 ┗ 📄 README.md
```

\---

## 🪜 How It Works (Step by Step)

### Step 1️⃣ Install the dependency

```python
!pip install yfinance
```

`yfinance` is the only library that is not pre-installed in Colab/Jupyter. It is a wrapper around Yahoo Finance's data.

### Step 2️⃣ Import libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import yfinance as yf
```

All required libraries for data handling, plotting and data download are loaded here.

### Step 3️⃣ Start the interactive loop

```python
while True:
    symbol = input("Enter the stock symbol (or 'Quit' to exit):").upper()
    if symbol == "QUIT":
        break
```

* A `while True` loop keeps the program running so you can analyze multiple stocks.
* `.upper()` converts input to uppercase, so `reliance.ns` and `RELIANCE.NS` both work.
* Typing `Quit` stops the loop.

### Step 4️⃣ Fetch live company information

```python
stock = yf.Ticker(symbol)
info = stock.info

name = info.get("longName", "N/A")
price = info.get("currentPrice")
prev\\\_close = info.get("previousClose")
currency = info.get("currency", "USD")
```

`yf.Ticker()` creates a ticker object, and `.info` returns a dictionary of metadata. We pull four fields:

* 🏢 `longName`: full company name
* 💰 `currentPrice`: latest traded price
* ⏮️ `previousClose`: last session's closing price
* 💱 `currency`: INR, USD, etc.

Using `.get()` with defaults avoids a crash if a field is missing.

### Step 5️⃣ Calculate and display the daily change

```python
change = price - prev\\\_close
percent = (change / prev\\\_close) \\\* 100
print(f" Change: {change:+.2f} ({percent:+.2f}%)")
```

* **Change** = current price − previous close
* **% Change** = (change ÷ previous close) × 100
* The `+` format specifier always shows the sign (e.g. `-12.70 (-0.99%)`).
* The `if price and prev\\\_close:` check prevents errors when data is unavailable.

### Step 6️⃣ Take the date range as input

```python
start\\\_date = input("Enter the start date (yyyy-mm-dd):")
end\\\_date = input("Enter the end date (yyyy-mm-dd):")
```

The user decides the analysis window, from a few weeks to several years.

### Step 7️⃣ Download historical price data

```python
df = yf.download(symbol, start=start\\\_date, end=end\\\_date, interval="1d")
```

Downloads **daily** OHLCV data (Open, High, Low, Close, Volume) into a pandas DataFrame, indexed by date.

### Step 8️⃣ Calculate moving averages

```python
df\\\["7\\\_day\\\_MA"] = df\\\["Close"].rolling(window=7).mean()
df\\\["30\\\_day\\\_MA"] = df\\\["Close"].rolling(window=30).mean()
```

A **moving average (MA)** is the average of the last *N* closing prices, recalculated every day.

|Indicator|What it shows|
|-|-|
|7-day MA|Short-term trend, reacts quickly to price changes|
|30-day MA|Medium-term trend, smoother and slower|

> ⚠️ The first 6 rows (7-day MA) and first 29 rows (30-day MA) are `NaN` because there isn't enough history yet. This is why the green line starts later than the others in the chart.

### Step 9️⃣ Plot the chart

```python
plt.figure(figsize=(10, 6))
plt.plot(df\\\["Close"], label="Daily Price")
plt.plot(df\\\["7\\\_day\\\_MA"], label="7 Day MA")
plt.plot(df\\\["30\\\_day\\\_MA"], label="30 Day MA")
plt.title(f" {name} : Stock Price Analysis")
plt.xlabel("Date")
plt.ylabel("Price")
plt.legend()
plt.grid(True)
plt.show()
```

Three lines are drawn on one chart: daily close (blue), 7-day MA (orange) and 30-day MA (green), with a title, legend and grid for readability.

### Step 🔟 Handle errors gracefully

```python
except Exception as e:
    print("Invalid Symbol or Network Error")
```

Any failure (wrong ticker, no internet, bad date format) shows a friendly message instead of crashing, and the loop continues.

\---

## 🖼️ Sample Output

**Input:** `RELIANCE.NS` | **Date range:** `2021-02-23` to `2021-10-23`


![Executive Overview](Stock-price-analyzer/output.png)  

\---

## 🔍 Key Insights from the Sample

Reading the Reliance Industries chart like an analyst:

* 📉 **Downtrend, then recovery:** Price fell from about ₹990 in March to a low near ₹860 in late April/May 2021, then began recovering.
* 🚀 **Strong rally from September:** The stock climbed from roughly ₹950 to above ₹1,230 by October, a gain of about 30% in two months.
* 🔀 **Moving-average crossovers:**

  * Around **June**, the 7-day MA crossed above the 30-day MA, a classic *bullish* signal.
  * Around **July–August**, the 7-day MA fell below the 30-day MA, a *bearish* signal that preceded a consolidation phase near ₹940–960.
  * After **late August**, the 7-day MA stays above the 30-day MA, confirming the uptrend.
* 📏 The 30-day MA is visibly smoother and lags the price, as expected.

> 💡 \\\*This is a descriptive analysis of historical data, not financial advice.\\\*

\---

## ▶️ How to Run

### Option A: Google Colab (easiest) ☁️

1. Open the notebook in Colab
2. Run all cells (`Runtime → Run all`)
3. Enter a ticker, e.g. `RELIANCE.NS`, `TCS.NS`, `AAPL`
4. Enter start and end dates in `yyyy-mm-dd` format

### Option B: Local machine 💻

```bash
# 1. Clone the repository
[git clone https://github.com/Pratikkohad1999/python-yfinance-complete-stock-analyser.git]
cd <python-yfinance-complete-stock-analyser>

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\\\\Scripts\\\\activate

# 3. Install dependencies
pip install yfinance pandas numpy matplotlib seaborn jupyter

# 4. Launch the notebook
jupyter notebook
```

### 🔤 Ticker format cheat sheet

|Market|Format|Example|
|-|-|-|
|NSE (India)|`SYMBOL.NS`|`RELIANCE.NS`, `INFY.NS`|
|BSE (India)|`SYMBOL.BO`|`RELIANCE.BO`|
|US|`SYMBOL`|`AAPL`, `MSFT`|

\---

## ⚠️ Known Issues \& Limitations

* **FutureWarning from yfinance:** Newer versions of `yf.download()` default `auto\\\_adjust=True`. This is harmless, but you can silence it with `auto\\\_adjust=True` (or `False`) explicitly.
* **Date input is not validated:** A wrongly formatted date triggers the generic error message.
* **Short ranges:** Ranges under 30 trading days will show no 30-day MA line.
* **Generic error handling:** One message covers invalid symbol, network issues and bad dates.
* **Live data:** `currentPrice` depends on Yahoo Finance and can be delayed or missing for some tickers.
* **Unused imports:** `numpy` and `seaborn` are imported but not used yet.

\---

## 🚀 Future Improvements

* ✅ Validate date format and check `end\\\_date > start\\\_date`
* 📊 Add a **volume bar chart** as a second subplot
* 📐 Add more indicators: **RSI, MACD, Bollinger Bands**
* 🔔 Automatically mark **golden cross / death cross** points on the chart
* ⚖️ Compare multiple stocks on one chart (normalized returns)
* 💾 Export the analyzed data to **CSV/Excel**
* 🌐 Convert into a **Streamlit** web app
* 📉 Add statistics: daily returns, volatility, max drawdown

\---

## 👤 Author

**Praatik Kohadd**

[![GitHub](https://img.shields.io/badge/GitHub-Pratikkohad1999-181717?style=for-the-badge&logo=github)](https://github.com/Pratikkohad1999)

<div align="center">

⭐ **If you found this project useful, please give it a star!** ⭐

</div>
