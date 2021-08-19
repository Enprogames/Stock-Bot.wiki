# Stock Bot Wiki

## Process for how the stock trading algorithm will work

![](https://github.com/Enprogames/Stock-Bot/blob/main/Documentation/stock_algorithm_app_structure.jpg)

## Trading Algorithm
Continually loops and sees if new data is available from the Data Provider objects.

## Data Provider (ticker.py)
Class which will hold up-to-date stock data within instances. Each stock data provider object will hold data about a single ticker e.g. 'MSFT'.

Each time new data is retrieved, the object will attempt to update itself for any new data from the data provider API if the current data is older than a certain amount. For example, if new data is being retrieved by the trading algorithm, and the data is older than one minute, new data will be retrieved. 

## Trader (trade_stocks.py)
Trade a certain amount of a specific stock.
