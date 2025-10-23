# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Streamlit-based investment simulator for dollar-cost averaging strategies (정액 투자 시뮬레이터). Simulates fixed-amount periodic investments in various assets (USD/KRW exchange rates, stocks, crypto) with support for multiple investment phases, interest rates, and risk scenarios.

## Development Commands

**Run the application:**
```bash
streamlit run app.py --server.enableCORS false --server.enableXsrfProtection false
```

**Install dependencies:**
```bash
pip3 install -r requirements.txt
```

**Dev Container:**
The project includes a `.devcontainer` configuration that automatically:
- Sets up Python 3.11 environment
- Installs dependencies from `requirements.txt`
- Runs the Streamlit server on port 8501
- Opens app.py by default

## Architecture

### Application Structure

The app is organized into 7 major sections (see comments in app.py:11-596):

1. **Page & Authentication** (lines 11-41): Password protection using session state
2. **Styling & CSS** (lines 43-95): Custom CSS for UI components
3. **Sidebar Inputs** (lines 97-237): User configuration interface with save/load capability
4. **Data Functions** (lines 239-254): Cached data retrieval with ttl-based expiry
5. **Auto-Update** (lines 256-272): Background thread scheduler for hourly data refresh
6. **Simulation Engine** (lines 274-384): Core calculation logic
7. **Main UI & Tabs** (lines 386-595): Results display with 3 tabs (성과/차트/역산)

### Key Implementation Details

**Investment Simulation Flow:**
- Supports 3-phase lifecycle: Purchase Period → Holding Period → Conversion Period
- Purchase phase: Dollar-cost averaging with configurable intervals (daily/weekly/monthly/yearly)
- Holding phase: Assets held without additional purchases
- Conversion phase: Compound interest applied annually

**Data Handling:**
- Uses Yahoo Finance API via yfinance library (data available from 2003-12-01)
- Implements forward-fill (`method='ffill'`) to handle missing dates in price data
- Caches price data for 1 hour (`@st.cache_data(ttl=3600)`)
- Latest price cached for 5 minutes (`ttl=300`)
- Background scheduler clears cache hourly to force refresh

**Currency Conversion for Overseas Investment:**
- When `overseas_investment=True`, fetches USDKRW=X data separately
- Multiplies asset price by exchange rate: `effective_price = asset_price * usd_krw_rate`
- Uses timezone-aware datetime handling to align price and exchange rate data

**Average Purchase Price Calculation:**
- Uses cumulative reciprocal method for accurate average: `avg_price = total_invested / total_units`
- Tracks cumulative effective price for each purchase date
- Formula: `cumulative_effective_prices[i] = (i+1) / sum(1/price[0:i])`

**Risk Scenarios:**
- Runs simulation 3 times with different interest rates:
  - Base: User-specified rates
  - Optimistic: Base + risk_adjustment
  - Pessimistic: Base - risk_adjustment
- All scenarios use identical market data; only interest rates vary

### Important Files

- **app.py**: Main application (current version)
- **app_backup.py**: Previous version backup
- **krw.csv**: Historical KRW exchange rate data (from 1990-03-02, not actively used by app)
- **index.html**: HTML table containing Korean inheritance/gift tax law comparison (reference material, not served by app)

### Session State Management

Critical session state variables:
- `authenticated`: Tracks password authentication status
- `scheduler_started`: Prevents duplicate background scheduler threads
- `next_update`: Timestamp for next scheduled data refresh
- `date_input`: Selected maturity date (to maintain state across reruns)
- `uploaded_config`: Stores loaded configuration JSON

### Password Security

**IMPORTANT**: The app uses hardcoded password `PASSWORD = "secret123"` (app.py:21). This should be moved to environment variables or secure configuration for production deployment.

## Data Constraints

- Yahoo Finance data only available from 2003-12-01 onwards
- If user selects earlier start date, app automatically adjusts to earliest available date (app.py:299-301)
- Price data is reindexed to match investment interval dates using forward-fill
- Timezone handling: App preserves timezone from yfinance data and applies to all date ranges

## Configuration Save/Load

Users can download current settings as JSON (app.py:226-227) and upload to restore configuration (app.py:229-236). Configuration includes all simulation parameters except the maturity date timezone.

## Testing Considerations

When modifying simulation logic:
- Test with different time ranges (especially <1 year and >10 years)
- Verify timezone consistency between price data and date ranges
- Check edge cases: empty purchase period, zero holding period, overseas vs domestic
- Validate goal calculation convergence (app.py:556-573 uses binary search, max 30 iterations)

## Common Pitfalls

- **Early st.set_page_config()**: Must be called before any Streamlit commands (app.py:14-18)
- **Timezone mismatches**: Always check if dates need `.tz_localize()` or `.tz_convert()` (app.py:291-296)
- **Session state initialization**: Check existence before access to avoid KeyError (app.py:131-132)
- **Cache invalidation**: `st.cache_data.clear()` affects all cached functions globally (app.py:260)
- **Thread daemon mode**: Background scheduler uses `daemon=True` to auto-terminate with main thread (app.py:272)
