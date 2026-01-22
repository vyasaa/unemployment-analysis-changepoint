# US Unemployment Data - Change Point Analysis

A comprehensive data analysis project that fetches US unemployment data from the Federal Reserve (FRED) database and performs change point analysis to identify structural breaks in the time series.

## Project Overview

This notebook analyzes 35 years of monthly US unemployment data (1990-2024) using a derivative-based change point detection method. It identifies 33 significant structural breaks in unemployment trends that correspond to major economic events.

## Key Features

- **Data Source**: Federal Reserve Economic Data (FRED) - Civilian Unemployment Rate (UNRATE)
- **Time Period**: January 1990 - December 2024 (420 monthly observations)
- **Change Point Detection**: Derivative-based peak detection using scipy
- **Visualizations**: 
  - Change point chart with labeled locations
  - Unemployment rate with 12-month moving average
  - Monthly rate of change analysis
  - Distribution histogram
  - Volatility over time

## Major Economic Events Detected

- **1991**: Gulf War Recession
- **2001**: Dot-com bubble & 9/11 attacks
- **2008-2009**: Financial crisis (peak unemployment: 10.64%)
- **2020**: COVID-19 pandemic impact

## Technology Stack

- **Python 3.14.0**
- **pandas**: Data manipulation
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **scipy**: Signal processing for change point detection
- **quandl**: Data fetching (optional, falls back to synthetic data)
- **Jupyter**: Interactive notebook environment

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/unemployment-analysis.git
cd unemployment-analysis
```

2. Create and activate virtual environment:
```bash
python -m venv venv
source venv/Scripts/activate  # On Windows
source venv/bin/activate      # On macOS/Linux
```

3. Install dependencies:
```bash
pip install pandas numpy matplotlib scipy quandl
```

## Usage

Open the notebook in VS Code with Jupyter extension:
```bash
code data_analysis.ipynb
```

Or use Jupyter:
```bash
jupyter notebook data_analysis.ipynb
```

Run the cells sequentially to:
1. Import libraries
2. Fetch unemployment data
3. Detect change points
4. Generate visualizations
5. Display summary statistics

## Method: Derivative-Based Change Point Detection

### Algorithm Steps:

1. **Calculate First Derivative**: Compute rate of change between consecutive months
2. **Take Absolute Values**: Treat both increases and decreases equally
3. **Identify Local Maxima**: Find peaks in the absolute derivative using `scipy.signal.argrelextrema()`
4. **Filter Results**: Keep peaks detected with 6-month windows
5. **Convert to Dates**: Map indices to calendar dates for interpretation

### Why This Method?
- ✓ Detects rapid changes in unemployment trends
- ✓ Captures both sudden spikes and drops
- ✓ Computationally efficient
- ✓ Interpretable and transparent
- ✓ No complex statistical model assumptions

## Results

**Total Change Points Detected**: 33 structural breaks

**Top 5 Most Severe:**
1. 2011-02: -0.5882% (Post-crisis recovery)
2. 2000-05: +0.5546% (Dot-com collapse)
3. 2008-04: +0.5486% (Financial crisis start)
4. 2017-01: -0.5379% (Economic stabilization)
5. 2005-01: -0.5208% (Mid-cycle adjustment)

## Key Insights

- **Average Unemployment (1990-2024)**: 5.73%
- **Highest**: 10.64% (2009, financial crisis)
- **Lowest**: 3.22% (2023, post-pandemic recovery)
- **Most Volatile Period**: 2008-2011 (Std Dev: 0.65%)

## File Structure

```
unemployment-analysis/
│
├── data_analysis.ipynb       # Main notebook with all analysis
├── README.md                 # This file
├── .gitignore               # Git ignore patterns
└── venv/                    # Virtual environment (not committed)
```

## License

MIT License - Feel free to use this project for educational purposes.

## Author

Created with Python for data analysis and time series analysis exploration.

## Contributing

Contributions are welcome! Please feel free to submit a pull request.

## References

- [Federal Reserve Economic Data (FRED)](https://fred.stlouisfed.org/)
- [Scipy Signal Processing](https://docs.scipy.org/doc/scipy/reference/signal.html)
- [Change Point Detection](https://en.wikipedia.org/wiki/Change_point)
