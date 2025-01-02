![image](./images/overall.png) 

StockTicker is a Windows application that runs as a simple, non-invasive 
ticker bar on your screen. You can add as many symbols as you like, set alarms, summarise your portfolio etc.

The app requires a source(s) of data and at one time, that source was solely the free Yahoo Finance API
that delivered 15 minute delayed quotes. That service has become unreliable (StockTicker still attempts to use nevertheless, 
just in case) so the app tries other sources too, some require you to go and get a license key;

* [IEX](https://cloud.iexapis.com), 
* [AlphaVantage](https://www.alphavantage.co), 
* [MarketStack](http://api.marketstack.com).
* [TwelveData](https://api.twelvedata.com), 
* [Finnhub](http://finnhub.io).
* [Tiingo](http://tiingo.com).
* [Yahoo](https://query2.finance.yahoo.com) (free),
* [Reuters](https://in.reuters.com) (free),

It tries all of these providers (those that you have a key for or are free) in this order
until it has price information for your symbol.

Many of these providers support exchanges outside the US but the trick is to formulate your 
symbol to indicate the required exchange e.g. British Telecom is listed on the London
Stock Exchange so the ticker symbol is `BT-A.L` where the `.L` is signifying the LSE. For all other symbols, the
name as found on Yahoo Finance/Google etc. will work fine.

Currency conversion is carried out using data from the following services, in this order (assuming you have keys); 
[IEXCloud](https://iexcloud.io),
[FreeCurrency-API](https://app.freecurrencyapi.com),
[ExchangeRate-API](https://www.exchangerate-api.com) (free)

All data is shown summarised in both your local currency and in the traded currency. These are set 
in the Settings dialog and also when you enter your trade in the Symbols form.

There are 4 fundamental dialogs that you can use in the application;
* **[Ticker Bar](https://github.com/steveohara/stockticker/wiki/Ticker-Bar)** - where a summary of your symbols is shown
* **[Settings](https://github.com/steveohara/stockticker/wiki/Settings)** - where you can set general display characteristics
* **[Symbols](https://github.com/steveohara/stockticker/wiki/Symbols)** - where you manage your symbols, display, currency etc.
* **[Preview](https://github.com/steveohara/stockticker/wiki/Preview)** - the summary that shows when you hover over a symbol

