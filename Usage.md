## Variables:
  - **key, secret**: This is where you enter your API KEYS from your exchange of choice, make sure that you enable trading & enable futures if you are using binance.
  - **auto_qty**: Toggle this True/False to enable automatic position sizing based on your balance.
  - **percentbal**: Use a percentage value here to be used the auto_qty setting, this will tell the bot how much of your balance to use for each buy. Ths bot can be very aggressive on big moves so you want to make sure you account for a multitude of buys/sells to come through at any given time, we recommend using a value of less the 0.25 here, higher than that is considered VERY AGGRESSIVE if you would like to run more conservative lower this value.
  - ****: 
  - ****: 
  - ****: 
  - ****: 
  - ****: 
  - ****: 
  - ****: 
  - ****: 
  - ****: 
  - ****: 

  - **botName**: name for your bot [LHP001]
  - **maxPositions**: Maximum orders you want to have open at the same time [3] 
  - **maxPairs**: Maximum pairs you want to trade, always the top of the chart is used [8]
  - **openOrderIsolationPercentage**: "10" Only trade open order pairs when X percentage of wallet balance is reached
  - **tradingMode**: Choose a mode to base match your pairs. Modes: 1. staticPairs 2. whitelist 3. tradingAge
  - **staticPairs**: Trade only the pairs you want to trade
  - **whitelist**: Set your personal whitelist of pairs you want to be able to trade
  - **tradingAge**: All coins below trading age will not be traded
  - **blacklist**: You can blacklist coins that are above your trading age, so they won't be traded
  - **tradePairs**: "1" Choose 1, 2, 3 or 4, depending what chart your wan't to base your pairs on (1. Top 10 burned by Volume - 24h, 2. Top 10 by Liq-Events - 24h, 3. Average Liq-Volume in USD - 24h, 4. Average Liq-Amount - 24h)
  - **fundingRateThreshold**: true or false, default is false, set to true if you don't want to trade pairs with a high Funding Rate
  - **maxFundingRate**: For explanation about funding rate you can read this https://www.binance.com/en/support/faq/360033525031  
  - **tradingEnabled**: if unchecked, will not run WebSocket process.
  - **refreshTime**: the interval for script getting new values for coins.json (default: 5)

## Coin variables:
  - **longOffset**: "2.7" explanation
  - **shortOffset**: "2.7" explanation
  - **lickValue**: "1000" explanation
