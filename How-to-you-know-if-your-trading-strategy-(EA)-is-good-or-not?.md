We can use strategy tester to check if your trading strategy is good or not?

1. Before you do anything in Strategy Tester, make sure that the EA you want to test is installed. You can do this by going to: File > Open Data Folder.

![data-folder](https://github.com/brucedls/myfxhub/blob/master/usage/images/data-folder.png)

2. From there, open this folder: MQL4 > Experts. Then drag your EA file into that folder.

![ea-folder](https://github.com/brucedls/myfxhub/blob/master/usage/images/EA-folder.png)

3. Now that your EA is installed, open MT4 and click on the Strategy Tester button.

![strategy-tester-button](https://github.com/brucedls/myfxhub/blob/master/usage/images/strategy-tester.jpg)

4. The Strategy Tester window will appear at the bottom of your screen. You are now ready to do your first test of your EA.

![strategy-tester](https://github.com/brucedls/myfxhub/blob/master/usage/images/strategy-tester.png)

5. Here is an explanation of the settings: 

In the first box, select your EA from the dropdown list.

  **Symbol**: Select the symbol that you want to backtest on.

  **Model**: Use the default Every tick setting.

  **Use Date**: Leave this box checked and select the From and To dates that you want to use for this test.

  **Visual mode**: Leave this box unchecked for now. You can also ignore all of the settings immediately to the right of this box. They will be grayed out anyway.

  **Period**: Select the timeframe chart that you want to test from the dropdown list.

  **Spread**: Leave as Current.

  **Expert properties button**: Click on this button to change the settings of the EA.

  **Symbol properties button**: You won’t have to use this button in this tutorial.

  **Open chart**: Only click this button after a test has been completed.

  **Modify expert**: This is only used to modify the source code of the indicator. You won’t need this for your first test.

  **Optimization**: Uncheck this box. We will get into optimization later in this post.

Once everything is setup, then click on the Start button.

Alright, this is where things may get confusing…

When you first start the test, the green bar will move from left to right. This first pass shows that the data is being loaded.

Then the green bar will reset and start moving from left to right again. This is when it’s actually testing.

You won’t see anything happening on the chart. MetaTrader 4 is testing in the background. 

This is the fastest way to backtest because it doesn’t have to constantly update the chart. If you want to see the results in real-time, go to the Graph tab at the bottom of the screen. That will show you the results of every trade, as it happens.

![graph](https://github.com/brucedls/myfxhub/blob/master/usage/images/graph.png)

6. You can also look on the Report tab to see the stats on your test.

![report](https://github.com/brucedls/myfxhub/blob/master/usage/images/report.png)

The Results tab will show you all the trades that were taken.

![results](https://github.com/brucedls/myfxhub/blob/master/usage/images/results.png)

Once the test is completed, you can click on the Open chart button and you will see all the trades that were taken.

![trades](https://github.com/brucedls/myfxhub/blob/master/usage/images/chart-trades.png)

7. How to Use Visual Mode in Strategy Tester

Visual mode will open a chart and show you the execution of every single trade.

In order to use visual mode, simply check the Visual mode box before you click the Start button on your test.

![visual mode](https://github.com/brucedls/myfxhub/blob/master/usage/images/visual-mode.jpg)