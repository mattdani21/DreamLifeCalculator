# Lifestyle cost calculator

Start with a monthly budget and work backwards to the gross income it would take to fund it. This Streamlit app has separate views for South Africa, South Korea, the Netherlands and the United States.

## How the estimate works

The [interface](main.py) breaks down spending on housing, transport and other expenses. The [calculation](utils.py) uses one effective tax rate that you choose:

```text
monthly gross income = monthly expenses / (1 - tax rate as a fraction)
annual gross income  = monthly gross income × 12
```

For example, at a 25% effective rate, a monthly budget of 30,000 requires 40,000 before tax. Move the rate slider to see how sensitive that estimate is to the assumption.

The country views use local currencies. They do not calculate statutory income tax or adjust for exchange rates. Treat the result as a budgeting scenario, not financial advice.

## Run locally

With Python 3.11 and Poetry installed, run these commands from the repository root:

```sh
poetry install --no-root
poetry run streamlit run main.py --server.address 127.0.0.1
```

Open the local URL Streamlit prints. The app only needs the Python files and dependencies; the separate notebook is not part of the calculator.
