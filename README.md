# The-Monte-Carlo-Risk-Engine
The Objective: Move beyond static Excel forecasting by building a Monte Carlo simulation. This model will forecast a stock's future price path using Geometric Brownian Motion (GBM) to assess investment risk.

# The Theory: 
A single prediction is dangerous. Monte Carlo runs 10,000 different possible future realities based on historical volatility and returns. The formula for the asset path uses advanced calculus, expressed as $S_t = S_{t-1} \cdot e^{(r - \frac{1}{2}\sigma^2)\Delta t + \sigma \sqrt{\Delta t} Z}$, where $Z$ is a random variable.
# Execution Steps:
# 1. Data Extraction: 
Write a script using yfinance to download 5 years of daily adjusted closing prices for a target ticker (e.g., AAPL).
# 2. Calculate Metrics: 
Compute the daily logarithmic returns, historical volatility ($\sigma$), and the compound annual growth rate (CAGR).
# 3. Build the Simulation: 
Use NumPy arrays to generate 10,000 random walk scenarios for the next 252 trading days.
# 4. Determine Risk Profiles: 
Calculate the 5th and 95th percentiles of the final simulated prices. This gives you the Value at Risk (VaR)—the maximum expected loss under normal market conditions.

# The AI Edge: 
Integrate an LLM API to automatically generate a human-readable risk summary paragraph based on the 5th percentile VaR output, formatting it exactly like an investment memo.
