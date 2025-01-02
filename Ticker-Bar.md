## Main Display Window
This is the main display area. It can be dragged anywhere on any screen, expanded by dragging the sizer
handles at the left/right ends and forms the main jumping off point for all other
dialogs.

Right mouse click anywhere on the bar, and it will show you the available options; Settings,
Symbols, Refresh etc. 

![image](./images/tickerbar.png)

The ticker bar is divided into 2 sections, the contents of which are adjustable 
using the Settings;

### Summary
* **Portfolio Value** - This area of the display shows you the total position of your 
portfolio i.e. all the values of the all the stocks multiplied by the number of 
stocks you hold and summed together.  This is displayed as the Value, a similar 
sum is done using the price you paid for the stock and this is displayed 
as the Cost.  The difference is also displayed with a colour to indicate 
whether you are up, down or level. This area can optionally show you a daily status.  

* **Stock Totals** - This is a summary of all positions of all your stocks when 
holdings of the same stock are summed together i.e. if you had 500 USU at $5 
and 500 USU at $7 then this would show USU at your average cost of $6 - this 
is your cost base.  It will show the current price for the stock and also any 
variation in percentage from your cost base.

### Stock Values
* This is where each of your holdings is displayed.  The name of the holding, it's 
current value, the price you paid for it and the variation as a percentage can 
all be displayed along with a colour to indicate whether the stock is up or down 
from the price you paid. 
* If there are more symbols than can be displayed, then this area will scroll to accommodate them all. 
* Double-clicking on a symbol launches the symbol in Yahoo Finance. 
* If you hover over a symbol, a preview of that symbol will pop up that gives you a [summary 
of the stock](https://github.com/steveohara/stockticker/wiki/Preview) with graph of past performance.

## Right-Click Menu
![image](./images/menu.png)

* **Edit Symbols** - How you add symbols to display** - see Editing Symbols
* **Edit Settings** - Where you change the look and feel of your display and what to display in the summary area - see Editing Settings
* **Font Size** - This is where you can change the font size used by the ticker - I've provided what I think is a small but decent set of sizes to choose from that will work for everyone.
* **Scroll** - This is the speed with which you want the scrolling area to whizz past you.  In actual fact, I stretch my display out so that it never scrolls, I find it too distracting if there is something continually moving on the screen.
* **Dock** - This allows you to Dock the application to the top or bottom of the Desktop.  This means that any other windows that are maximised will never overlap the ticker display.  To undock the display, either select "No Docking" or simply drag the ticker away from an edge and the docking is automatically removed.
* **Refresh** - Don't want to wait for the display to refresh itself?  Click this to get the current prices immediately.  (The ticker automatically refreshes the data every 30 seconds)
* **Keep the ticker on top of other windows** - Ensures that the ticker is never obscured by other applications 
* **Run at Startup** - Click this option and the application will be added to your Startup programmes so that it runs automatically every time you start Windows.
* **Help** - Show this User Guide
* **About** - Show the version number etc
* **Check for new version** - Checks the Pivotal server for any new versions that might have been made available (not working :grimacing:)
* **Export**
  * **Export to CSV (All)** - Exports all symbols, including historic and disabled symbols, stock trades/values to a CSV file
  * **Export to CSV (live)** - Exports only the enabled (live) symbols stock values to a CSV file
  * **Export to CSV (summarised)** - Exports only the enabled (live) symbols as summarised stock values to a CSV file
* **Exit** - Close and exit the ticker

