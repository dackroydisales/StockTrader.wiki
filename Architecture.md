StockTrader will be implemented with the following technologies:

* `JavaScript` for game logic,
* `HTML5` for rendering,
* and `Browserify` for bundling js files.

In addition to the entry file, there will be three scripts involved in the project:

`investments.js`: This file will handle the logic for tracking and randomly updating the stock price using Math.rand(), as well as tracking the user's current funds and investment strategy.

`ticker.js`: This file will be responsible for updating the parameters of the stock price chart with each stock tick - most importantly, updating the minimum and maximum values of the graph as the stock price increases and decreases in value.

`settings.js`: This file will receive inputs to change certain constants (colors, bull/bear market, starting funds) in the file according to the current settings.