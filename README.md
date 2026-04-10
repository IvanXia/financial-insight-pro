# Financial Insight Pro (ACC102)

`Financial Insight Pro` is an interactive Streamlit tool for two-year financial statement comparison using Yahoo Finance data.

## 1) Technical Execution (30%)
- Uses `yfinance` to fetch annual `income_stmt` and `balance_sheet`.
- Cleans and aligns statement periods for consistent two-year comparison.
- Calculates core metrics and YoY growth with error-safe logic.
- Provides interactive UI with `st.metric`, chart, and data table.

## 2) Problem Definition (20%)
- Analysis target: quickly evaluate business performance and financial stability.
- Selected variables are directly relevant to ACC102 fundamentals:
  - Revenue
  - Net Income
  - Total Assets
  - Total Liabilities
  - Gross Margin
  - Debt Ratio

## 3) Depth of Insight (20%)
- Moves beyond raw values by adding:
  - Ratio analysis (Gross Margin, Debt Ratio)
  - YoY trend analysis for profitability and balance sheet quality
- Includes short auto-generated insight bullets for non-technical users.

## 4) Product Design (20%)
- User-friendly ticker input at top.
- Metric cards for high-level interpretation.
- Grouped bar chart for Revenue vs Net Income trend comparison.
- Cleaned data table to preserve transparency and auditability.

## 5) Standards & Reflection (10%)
- Includes limitations and responsible AI disclosure in app output.
- Highlights data source risk, label mismatch risk, and limited two-year horizon.
- Suggests validation before high-stakes financial decisions.

## Run Instructions
1. Install dependencies:
   - `pip install streamlit yfinance pandas numpy plotly`
2. Run app:
   - `streamlit run app.py`

