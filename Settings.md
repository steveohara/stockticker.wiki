## Settings Dialog

This allows you to set the colours and the behaviour of the ticker bar and, it's also the
place where you can back/restore all your data.

![image](./images/settings.png)

### General
| Setting           | Description                                                                                                                                                                                                                                                                                                                                                                              |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Proxy Server**  | If you have to use a proxy server to access the outside world (perhaps you are accessing Yahoo from within a corporation), then you can specify the proxy address here.  The address can be a fully qualified domain name e.g. www.myproxy.com or an IP address e.g. 192.168.0.1  The address must also have the port number on the end e.g. www.myproxy.com:8989, 192.168.0.1:3180 etc. |
| **Update Every**  | This governs how often the ticker checks for changes to values from the price providers. The minimum value is 1 and the maximum 30.                                                                                                                                                                                                                                                         |
| **Always on top** | If checked (default), the ticker will float over the top of all other windows.                                                                                                                                                                                                                                                                                                           |

### Colours, Fonts & Sounds
| Setting                     | Description                                                                                                                                                                                                                                                                            |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Colours, Fonts & Sounds** | This dictates how you want the ticker to look and what colours to show the text when a stock is down or up on your cost. These values affect all parts of the display including the summary.                                                                                           |
| **Currency Conversion**     | This is where you tell the ticker how to convert the stock values into your local currency.  The currency code is the standard international monetary abbreviation (GBP, USD etc) and the symbol is the character you want to display on the screen. The symbol has a double meaning** | if you use $,£,€ etc then this character precedes the value e.g. £100.  However, if specify a letter e.g. p,c etc then this proceeds the value and also causes the value to be scaled by 100 in calculations e.g. 23p |
| **High/Low Alarm**          | These are alternative WAVE (.wav) files to use instead of the built-in alarm sounds                                                                                                                                                                                                    |

### Summary
| Setting                                                                  | Description                                                                                                                                                                                    |
|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Show Total Profit & Loss**                                             | This tells the ticker to display the complete profit or loss for all your positions i.e. if I cashed in the whole lot, what would I have lost or gained.                                       |
| **Show Total Profit & Loss as a Percentage**                             | This tells the ticker to display the complete profit or loss for all your positions as a percentage gain/loss.                                                                                 |
| **Show Total Cost of Investments**                                       | The total summed amount of money you have paid for all your stocks.                                                                                                                            |
| **Show Total Current Value of Investments**                              | The total value of all your stocks summed together.                                                                                                                                            |
| **Show Daily Change**                                                    | The total daily delta as both local currency and percentage                                                                                                                                    |
|                                                                          |
| **Show the Current Price of each Stock**                                 | The current market price for the stock.                                                                                                                                                        |
| **Show the Average Cost of each Stock (Cost Base)**                      | This is the cost base of each of your holdings and is only of interest if you have shares from the same company that you bought at different times and at different prices.                    |
| **Show the Difference of Base Cost Against Current Price as Percentage** | This is the difference between your average price you paid for all your stock and the current price of that stock expressed as a percentage.                                                   |
| **Show average for stocks with multiple buys**                           | Shows a single stock value even if you have multiple trades for that stock and averages the cost base                                                                                          |
| **Currency Code**                                                        | The international currency code you want the summary displayed in e.g. GBP, USD, AUD etc                                                                                                       |
| **Currency Symbol**                                                      | The character you want to display on the screen.  The currency symbol has a double meaning                                                                                                     | if you use $,£,€ etc then this character precedes the value e.g. £100.  However, if specify a letter e.g. p,c etc then this proceeds the value and also causes the value to be scaled by 100 in calculations e.g. 23p |
| **Total Investment**                                                     | This is the amount of money, in the local currency, that you have invested in stocks                                                                                                           | including those that you currently don't hold.  Let's assume you traded in stocks before getting this ticker then this is the amount of money that you have ever thrown into the pot, minus any profit you have ever taken out in cash.  This value is used to give you a true profit/loss display (in brackets) i.e. all your current positions might be up, but you could have previously lost a shed load in previous holdings. |
| **Margin**                                                               | This is the amount of money that you have invested in the shares that belongs to your margin/debit account i.e. how much you borrowed to buy more shares.  This value is taken from the profit |

### API Keys
Tokens for each of the stock price providers that you have purchased a license for.

You can enter multiple (if you have multiple subscriptions) and the ticker 
will try them all in the order shown on the screen.

## Backup & Restore
The Backup button allows you to save all your settings and symbols to a file.  
The Restore button will allow you to bring back settings from a backup file - 
this completely overwrites any previous settings.

**Note**:- 

All your settings and symbols are actually stored in the Windows Registry 
under the key `HKEY_USERS\S-1-5-21-1643697016-593562206-3689861588-1001\SOFTWARE\Classes\VirtualStore\MACHINE\SOFTWARE\WOW6432Node\Pivotal\StockTicker`.
If you want to know why that is, do a bit of Googling to find where Microsoft talk about the 'Virtualized Registry' concept and what
that means for registry setting of 32bit applications etc.

Backup/restore files are in fact .REG files but you should not use those directly with RegEdit, always use StockTicker to backup/reload the files
otherwise you will run into issues of permissions and just plain putting the data in the wrong place.

