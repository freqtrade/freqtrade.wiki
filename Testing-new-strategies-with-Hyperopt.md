What I would love to have more people do is take a look at out Hyperopt file here:

https://github.com/gcarq/freqtrade/blob/develop/freqtrade/optimize/hyperopt.py

There is two places you need to change to add a new buy strategy for testing:
 
First, the strategy is built here:
https://github.com/gcarq/freqtrade/blob/develop/freqtrade/optimize/hyperopt.py#L174

There you have two different type of indicators: what I call guards and triggers.

- Guards are conditions like "never buy if ADX < 10", or never buy if current price is over EMA10
- Triggers are ones that actually trigger buy in specific moment, like "buy when EMA5 crosses over EMA10" or buy when close price touches lower bollinger band

HyperOpt will, for each eval round, pick just ONE trigger, and possibly multiple guards. so that the constructed strategy is something like "buy exactly when close price touches lower bollinger band, BUT onlly if ADX > 10" so a combination of the above.

After doing this, you need to add the new guards and triggers to be hyperopt parameters. You do this by adding them here:
https://github.com/gcarq/freqtrade/blob/develop/freqtrade/optimize/hyperopt.py#L56

If it's a trigger, you add one line to the 'trigger' choice group and that's it.

If it's a guard, you will add a line like this:

```
        'rsi': hp.choice('rsi', [
            {'enabled': False},
            {'enabled': True, 'value': hp.quniform('rsi-value', 20, 40, 1)}
        ]),
```

this says, "one of guards is RSI, it can have two values, enabled or disabled. If it is enabled, try different values for it between 20 and 40".

So the part of the strategy builder using the above setting looks like this:

```
        if params['rsi']['enabled']:
            conditions.append(dataframe['rsi'] < params['rsi']['value'])
```

It checks if Hyperopt wants the RSI guard to be enabled for this round (`params['rsi']['enabled']` and if it is, then it will add a condition that says that RSI must be < than the value hyperopt picked for this evaluation, that is given in the `params['rsi']['value']`.

That's it. Now you can add new parts of strategies to Hyperopt and it will try all the combinations with all different values in the search for best working algo.

If you want to test an indicator that isn't used by the bot currently, you need to add it to `analyze.py` here:
https://github.com/gcarq/freqtrade/blob/develop/freqtrade/analyze.py#L73-L92



### Adding new buy signal from Hyperopt result
Given following result from hyperopt:
```
{
  "adx": 1,
  "adx-value": 15.0,
  "fastd": 1,
  "fastd-value": 40.0,
  "green_candle": 1,
  "mfi": 0,
  "over_sar": 0,
  "rsi": 1,
  "rsi-value": 37.0,
  "trigger": 0,
  "uptrend_long_ema": 1,
  "uptrend_short_ema": 0,
  "uptrend_sma": 0
}
```

You have to look from [freqtrade/freqtrade/optimize/hyperopt.py](https://github.com/gcarq/freqtrade/blob/develop/freqtrade/optimize/hyperopt.py#L170-L200) what those values match to.   
  
So for example you had `adx-value: 15.0` (and `adx: 1` was true) so we would look at `adx`-block from [hyperopt.py](https://github.com/gcarq/freqtrade/blob/develop/freqtrade/optimize/hyperopt.py#L178-L179). That translates to the following code block to [analyze.populate_buy_trend](https://github.com/gcarq/freqtrade/blob/develop/freqtrade/analyze.py#L73)
```
(dataframe['adx'] > 15.0)
```
  
So translating your whole hyperopt result to as the new buy-signal would be the following
```
def populate_buy_trend(dataframe: DataFrame) -> DataFrame:
    dataframe.loc[
        (
            (dataframe['adx'] > 15.0) & # adx-value
            (dataframe['fastd'] < 40.0) & # fastd-value
            (dataframe['close'] > dataframe['open']) & # green_candle
            (dataframe['rsi'] < 37.0) & # rsi-value
            (dataframe['ema50'] > dataframe['ema100']) # uptrend_long_ema
        ),
        'buy'] = 1
    return dataframe
```