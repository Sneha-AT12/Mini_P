<h1 align="center">📈 Multi-Stock Real-Time Prediction System</h1>

<p align="center">
  <b>Track several stocks at once, see live price charts, 5-minute AI price predictions and buy, sell or hold signals in one web dashboard.</b><br>
  A mini project built with Python, Flask and Machine Learning.
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#problem">Problem Statement</a><br></li>
  <li><a href="#features">Features</a><br></li>
  <li><a href="#tools">Tools I Used</a><br></li>
  <li><a href="#how">How It Works</a><br></li>
  <li><a href="#api">API Endpoints</a><br></li>
  <li><a href="#limits">Limitations</a><br></li>
  <li><a href="#future">Future Scope</a><br></li>
  <li><a href="#run">How to Run This Project</a><br></li>
  <li><a href="#acknowledgements">Acknowledgements</a><br></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h1 id="overview">🔎 Overview</h1>

<h3>Welcome to the Multi-Stock Real-Time Prediction System.</h3>

<p>
Stock prices change every second, and watching many stocks at the same time is difficult.
This project is a <b>Flask web application</b> that fetches live market data with <b>yfinance</b>, predicts the next price with a
<b>Random Forest</b> model, and shows everything in a dark, terminal-style dashboard.
Each stock gets its own <b>live chart</b>, <b>current price</b>, <b>predicted price</b>, <b>confidence score</b> and <b>trading signals</b>.
</p>

<br>

<h1 id="problem">📌 Problem Statement</h1>

<p>
Beginners and students who follow the stock market have to switch between many websites to compare prices, indicators and trends.
They also have no simple way to see a short-term prediction next to the live price.
This project brings live prices, technical indicators and ML-based predictions for multiple stocks into one simple dashboard that updates automatically.
</p>

<br>

<h1 id="features">✨ Features</h1>

<table align="center">
  <thead>
    <tr><th align="left">Module</th><th align="left">What it does</th></tr>
  </thead>
  <tbody>
    <tr><td><b>📊 Multi-Stock Tracking</b></td><td>Track many stocks at the same time. AAPL, MSFT and TSLA are tracked by default, and you can add or remove any symbol.</td></tr>
    <tr><td><b>⚡ Live Updates</b></td><td>The dashboard refreshes automatically every 3, 5 or 10 seconds, as you choose.</td></tr>
    <tr><td><b>🤖 5-Minute Price Prediction</b></td><td>A Random Forest model predicts the next 5-minute closing price for each stock.</td></tr>
    <tr><td><b>📈 Live Charts</b></td><td>Chart.js line chart for every stock, comparing the actual price with the predicted price (last 10 points).</td></tr>
    <tr><td><b>🎯 Confidence Score</b></td><td>Each prediction comes with a confidence value between 60% and 90%, based on recent volatility.</td></tr>
    <tr><td><b>🚦 Trading Signals</b></td><td>Buy, Sell or Hold badges from Momentum and RSI.</td></tr>
    <tr><td><b>🧮 Market Summary</b></td><td>Shows how many tracked stocks are predicted to go up (bullish) and down (bearish).</td></tr>
    <tr><td><b>⚡ Quick Add</b></td><td>One-click buttons for popular stocks: AAPL, GOOGL, MSFT, TSLA, NVDA, AMZN, META, NFLX, AMD and INTC.</td></tr>
    <tr><td><b>🛟 Fallback Mode</b></td><td>If market data cannot be fetched, the app switches to generated demo data so the dashboard keeps running.</td></tr>
  </tbody>
</table>

<br>

<h1 id="tools">🛠️ Tools I Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>🐍 Python</b></td><td>Main programming language</td></tr>
    <tr><td><b>🌶️ Flask</b></td><td>Web server and API endpoints</td></tr>
    <tr><td><b>💹 yfinance</b></td><td>Live and intraday stock data from Yahoo Finance</td></tr>
    <tr><td><b>🐼 Pandas &amp; NumPy</b></td><td>Data handling, feature creation and calculations</td></tr>
    <tr><td><b>🌲 scikit-learn</b></td><td>Random Forest Regressor for price prediction</td></tr>
    <tr><td><b>📈 Chart.js</b></td><td>Live charts in the browser</td></tr>
    <tr><td><b>🎨 Bootstrap 5</b></td><td>Responsive dashboard layout</td></tr>
    <tr><td><b>🔀 Git &amp; GitHub</b></td><td>Version control and sharing the project</td></tr>
  </tbody>
</table>

<br>

<h1 id="how">⚙️ How It Works</h1>

<ol>
  <li><b>Data collection:</b> the app downloads 2 days of 5-minute data for the stock using yfinance.</li>
  <br>
  <li><b>Feature creation:</b> it calculates returns, volatility, moving averages (5, 10 and 20 periods), volume average and the 14-period RSI.</li>
  <br>
  <li><b>Model training:</b> a Random Forest (30 trees, max depth 8) learns to predict the next closing price from the current indicators and the last two closing prices. Models are cached and retrained after 30 minutes.</li>
  <br>
  <li><b>Prediction:</b> the latest data is passed to the model to get the predicted price for the next 5 minutes.</li>
  <br>
  <li><b>Signals:</b> the predicted change and the RSI are converted into signals.</li>
</ol>

<table align="center">
  <thead>
    <tr><th align="left">Signal</th><th align="left">Buy</th><th align="left">Sell</th><th align="left">Hold</th></tr>
  </thead>
  <tbody>
    <tr><td><b>Momentum</b> (predicted change)</td><td>above +0.5%</td><td>below -0.5%</td><td>in between</td></tr>
    <tr><td><b>RSI</b></td><td>below 30</td><td>above 70</td><td>30 to 70</td></tr>
  </tbody>
</table>

<br>

<h1 id="api">🔌 API Endpoints</h1>

<table align="center">
  <thead>
    <tr><th align="left">Endpoint</th><th align="left">Description</th></tr>
  </thead>
  <tbody>
    <tr><td><code>/</code></td><td>Main dashboard page</td></tr>
    <tr><td><code>/api/live/&lt;symbol&gt;</code></td><td>Live price, prediction, confidence and signals for one stock</td></tr>
    <tr><td><code>/api/batch?symbols=AAPL,MSFT</code></td><td>Predictions for several stocks in one request</td></tr>
    <tr><td><code>/api/stats</code></td><td>Number of cached models and system status</td></tr>
  </tbody>
</table>

<br>

<h1 id="limits">⚠️ Limitations</h1>

<ol>
  <li><b>Not financial advice:</b> this is a learning project. Predictions and signals should not be used for real trading decisions.</li>
  <br>
  <li><b>Short-term only:</b> the model predicts only the next 5-minute price, using about 2 days of data.</li>
  <br>
  <li><b>Demo data fallback:</b> when market data is not available (for example, internet issues or market closed), the app shows generated sample values, which are not real prices.</li>
  <br>
  <li><b>Simple confidence score:</b> the confidence is a volatility-based estimate, not a statistical guarantee.</li>
  <br>
  <li><b>Internet needed:</b> live data needs a stable connection and depends on Yahoo Finance availability.</li>
  <br>
  <li><b>No saved history:</b> prices and predictions are not stored in a database.</li>
</ol>

<br>

<h1 id="future">🚀 Future Scope</h1>

<ol>
  <li><b>Deep learning models</b> such as LSTM for better time-series prediction.</li>
  <br>
  <li><b>Database storage</b> to save price history and past predictions.</li>
  <br>
  <li><b>Accuracy tracking</b> to compare predicted prices with actual prices over time.</li>
  <br>
  <li><b>More indicators</b> such as MACD and Bollinger Bands.</li>
  <br>
  <li><b>News sentiment analysis</b> to include market news in the prediction.</li>
  <br>
  <li><b>User accounts and alerts</b> for price targets and watchlists.</li>
</ol>

<br>

<h1 id="run">▶️ How to Run This Project</h1>

<ol>
  <li>Clone the repository and open the folder:</li>
</ol>

```bash
git clone https://github.com/Sneha-AT12/Mini_P.git
cd Mini_P
```

<ol start="2">
  <li>Install the requirements:</li>
</ol>

```bash
pip install flask pandas numpy yfinance scikit-learn
```

<ol start="3">
  <li>Run the app:</li>
</ol>

```bash
python stockkkkk.py
```

<ol start="4">
  <li>Open your browser and go to <code>http://localhost:5000</code>.</li>
</ol>

<p>
When the app starts, it first pre-trains models for AAPL, MSFT, TSLA, GOOGL and NVDA, so the first start may take a few seconds.
</p>

<h3>📁 Project Structure</h3>

```text
📦 Mini_P
 ┣ 📄 stockkkkk.py       # Flask app, ML model and dashboard (HTML, CSS, JS)
 ┗ 📄 README.md
```

<br>

<h1 id="acknowledgements">🙏 Acknowledgements</h1>

<p>
This project was developed by <b>Sneha</b> as a mini project.
Thanks to the Flask, yfinance, scikit-learn, Chart.js and Bootstrap communities.
</p>

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
The Multi-Stock Real-Time Prediction System combines live market data, technical indicators and machine learning in one easy dashboard.
It helps students understand how stock prediction works, and it can grow with features such as deep learning models, a database and news sentiment analysis.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
