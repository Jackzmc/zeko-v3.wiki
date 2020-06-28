Modules are used for any function that you wish to run not as a command or event, or if you want to share functions between events/commands. 

# Syntax
```js
import Module from '../src/types/Module.js'
export default class extends Module {
    //Is ran on initalization. 
    constructor(client, logger) {
        super(client, logger);
    }

    //Will be ran on module reload or bot exit. optional.
    exit() {

    }
}
```

Simple start/exit methods exist and thats it. The rest is open for your own functions to be provided.
Parent fields accessible are `this.client` and `this.logger`