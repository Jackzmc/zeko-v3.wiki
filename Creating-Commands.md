Writing any command, event, or module for zeko uses the ESM/ES6 Module system.
This is a basic command template:
```js
import { Message, Client } from 'discord.js';
import Command, { FlagType, FlagList, CommandConfigOptions, CommandHelpOptions } from '../src/types/Command.js'
import Logger from '../src/Logger.js';

interface Flags extends FlagList {
    
}

export default class extends Command {
    constructor(client: Client, logger: Logger) {
        super(client, logger);
    }

    async run(msg: Message, args: string[], flags: FlagList) {

    }

    config(): CommandConfigOptions {
        return {
            
        }
    }

    help(): CommandHelpOptions {
        return {
            name: [],
            description: '',
            flags: {}
        }
    }

    exit(): void {

    }
}
```

If provided, the `exit()` method will be ran on command termination (hot reload or otherwise)
The constructor will always be ran on initiation.

Fields from the parent that are available: `this.client` and `this.logger`

## Command Config Properties
In the config property you can define these keys:
* usageIfNotSet - This will automatically send the help menu if there are no arguments, not running your code
* hideFlags - Will not automatically show the flags option above in help menu.
* hidden - Will not be shown in the help menu. 

## Command Help Properties
These properties will be used in the help menu
* name - Can either be a string or an array of names. First string will be main name
* examples - An array of example texts to add to the help menu
* description - Description of what the command does
* usage - A usage syntax for the command. Will automatically prepend client prefix
* fields - An array of discord embed fields (format: `[{name,value}]`)
* flags - Will parse flags into their correct types. Is optional, with default being strings [See above for example]
