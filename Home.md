# Stock Bot Wiki

## Process for how stock trading algorithm will work

![](https://github.com/Enprogames/Stock-Bot/blob/main/Documentation/Stock%20data%20processing.PNG)

## Trading Algorithm
Continually loops and sees if new data is available from the Data Provider objects.

## Data Provider
Class which will hold up-to-date stock data within instances. Each stock data provider object will hold data about a single ticker e.g. 'MSFT'.

Each time new data is retrieved, the object will attempt to update itself for any new data from the data provider API.
