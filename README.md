# QuanterLab for Claude

QuanterLab is a platform for testing trading strategies on historical data. This plugin connects Claude to your QuanterLab account and teaches it a careful testing routine: backtest a rule and compare it with simply holding the stock, check the result with a walk-forward, scan an index for candidates, and run the strategies you saved on the QuanterLab canvas.

## Adding QuanterLab

In Claude, Claude Desktop and Cowork, QuanterLab is in Anthropic's directory under the name QuanterLab.

In Claude Code, add this repository, quanterlab-ug/quanterlab-claude-plugin, as a plugin marketplace, then add the QuanterLab plugin from it.

## What you can ask

- "Backtest RSI(2) below 10 to buy and above 70 to sell on SPY over ten years. Did it beat just holding SPY?"
- "Is that result real or luck? Walk-forward it."
- "Scan the NASDAQ 100 for mean-reverting stocks."
- "Run my newest saved canvas strategy."
- "Follow that strategy as a simulated paper trade."

## What's inside

- The QuanterLab connector. The first time, you sign in with your QuanterLab account.
- Four skills that tell Claude how to use it well: backtest-a-rule, walk-forward-check, scan-for-candidates and run-a-saved-strategy.

## Data

The plugin runs nothing on your computer and stores nothing. Everything goes through the connector to your QuanterLab account: the rules you ask to test, and the tickers and their parameters. Runs happen on QuanterLab's servers on past daily data. Results come back in words, with a few rounded figures for runs of a year or longer, and as a card in the chat that sets the result against simply holding the same stock; a scan names the stocks or pairs that passed and the closest misses. Each finished run has its full report on QuanterLab, which opens without signing in.

QuanterLab places no orders, connects to no broker and moves no money: a paper trade is simulated on live prices. Nothing it returns is investment advice.

The privacy policy, the terms and the support contact are in this plugin's listing in Anthropic's directory and on QuanterLab's website.

## License

MIT, in the LICENSE file of this repository.
