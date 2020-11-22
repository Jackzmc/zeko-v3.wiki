There are two ways to access modules (and commands and events, but it is better to have modules for that):
* Via `client.managers.ModuleManager`
* From `ModuleManager.getInstance()`


## Example
```js
import Command from '../src/types/Command.js'
//second way
import ModuleManager from '../src/managers/ModuleManager.js'

export default class extends Command {
    constructor(client, logger) {
        super(client, logger);
        //via client.managers
        const queueModule = client.managers.ModuleManager.getCustomModule('queue', true)

        //via ModuleManager.getInstance()
        const queueModule = ModuleManager.getInstance().getCustomModule("queue", true)
```