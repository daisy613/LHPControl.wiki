**_LHPControl app features additional variable pair logic and a beautiful GUI wrapper and for @cryptognome's LickHunterPro bot._**

## Variables:
  - **key**: your API Key.
  - .... (insert stuff from Gnome's wiki)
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

# Coin variables:
  - **longOffset**: "2.7" explanation
  - **shortOffset**: "2.7" explanation
  - **lickValue**: "1000" explanation

