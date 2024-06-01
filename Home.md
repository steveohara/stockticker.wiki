![image](./images/overall.png) 

StockTicker is a Windows application that runs as a simple, non-invasive 
ticker bar on your screen. You can add as many symbols as you like, set alarms, summarise your portfolio etc.

The app requires a source of data and at one time, that source was solely the free Yahoo finance API
that delivered 15 minute delayed quotes. That service has long since become unreliable (it still attempts to use nevertheless, 
just in case Yahoo have a change of heart) so now the app expects that you've got a license key for one or more of 
the supported providers;

* [IEX](https://cloud.iexapis.com), 
* [AlphaVantage](https://www.alphavantage.co), 
* [TwelveData](https://api.twelvedata.com), 
* [MarketStack](http://api.marketstack.com).
* [Finnhub](http://finnhub.io).
* [Yahoo](https://query2.finance.yahoo.com) (free),
* [Reuters](https://in.reuters.com) (free),

It tries all of these providers (those that you have a key for or are free) in this order
until it has price information for your symbol.

Many of these providers support exchanges outside the US but the trick is to formulate your 
symbol to indicate the required exchange e.g. British Telecom is listed on the London
Stock Exchange so the ticker symbol is `BT-A.L`

Currency conversion is carried out using data from the following services, in this order (assuming you have keys); 
[IEXCloud](https://iexcloud.io),
[FreeCurrency-API](https://app.freecurrencyapi.com),
[ExchangeRate-API](https://www.exchangerate-api.com) (free)

All data is shown summarised in both your local currency and in the traded currency. These are set 
in the Settings dialog and also when you enter your trade in the Symbols form.

All data is stored in the Windows Registry so if you want to use the backup/restore
feature from the Settings dialog, you will need to run the application with 
Administrator privileges.

There are 4 fundamental dialogs that you can use in the application;
* **[Ticker Bar](https://github.com/steveohara/stockticker/wiki/Ticker-Bar)** - where a summary of your symbols is shown
* **[Settings](https://github.com/steveohara/stockticker/wiki/Settings)** - where you can set general display characteristics
* **[Symbols](https://github.com/steveohara/stockticker/wiki/Symbols)** - where you manage your symbols, display, currency etc.
* **[Preview](https://github.com/steveohara/stockticker/wiki/Preview)** - the summary that shows when you hover over a symbol

