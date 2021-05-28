The biggest difference between the filter condition and the execution condition is the "**shift**" in the indicator. 

You are not able to set the filter condition in terms of the index of the candlestick, but you can do it by execution condition.

![shift](https://github.com/brucedls/myfxhub/blob/master/usage/question3/shift.png)

The shift is equivalent to the index of the candlestick. The different value represents different candlestick. The value can be a number greater than or equal to 0. 0 represents the current candlestick, 1 represents the previous candlestick, 2 represents the candlestick 2, and so on:

![K-shift-example](https://github.com/brucedls/myfxhub/blob/master/usage/question3/K-shift-example.png)

For instance: our execution condition is that the highest price of candlestick 1 > the highest price of candlestick 2 on the 1-day timeframe, the lowest price of candlestick 1 > the lowest price of candlestick 2, you can set the execution conditions as follows: 

![K1-K2](https://github.com/brucedls/myfxhub/blob/master/usage/question3/K1-K2.png)

![K1-K2-2](https://github.com/brucedls/myfxhub/blob/master/usage/question3/K1-K2-2.png)

In this way, You can able to compare any index of indicator values.