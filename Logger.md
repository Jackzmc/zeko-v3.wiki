Zeko comes with a logger class useful to print nicer logs, with colors on supported systems.

Import the logger class with:
```js
import Logger from './src/Logger.js'
```

You will need to initialize the logger with a name (commands, events, and modules already have this done for them)

```js
const logger = new Logger('MyCustomLog');
```

### Available Methods
* **log** - Normal console.log
* **warn** - A normal console.warn but with yellow color
* **error** - A normal console.error but with red color
* **severe** - A console.error that will terminate the bot.
* **success** - A console.info with green coloring
* **debug** - A console.debug that will not print if `NODE_ENV=PRODUCTION`
* **info** - A console.info with color