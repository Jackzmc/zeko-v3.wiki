Writing any command, event, or module for zeko uses the ESM/ES6 Module system.
This is a basic command template:
```js
import Command from '../src/types/Command.js'
export default class extends Command {
        //msg: the plain discord.js Message class
        //args: Array of arguments (split by whitespace)
        //flags: Key-Value object of flag values (--flagname value)
        run(msg, args, flags) {
		
	}

        //Command configuration. Only optional method.
	config() {
		return {
			usageIfNotSet: false //Should it automatically print help menu if there are no arguments?
		}
	}

	help() {
            return {
                name: ['ping'], //Can be a string, or array of aliases (first one is main name)
                description: 'Show bot latency', //Description of the command
                usage: 'ping', //How to use the command, what arguments
                flags: {} //Used to help display what flags the command accepts
            }
        }
}
```

If provided, the `exit()` method will be ran on command termination (hot reload or otherwise)
The constructor will always be ran on initiation.

Fields from the parent that are available: `this.client` and `this.logger`

## Command Config Properties
In the config property you can define these keys:
* usageIfNotSet - This will automatically send the help menu if there are no arguments, not running your code
* flags - Will parse flags into their correct types. Is optional, with default being strings [See above for example]
* hideFlags - Will not automatically show the flags option above in help menu.
* hidden - Will not be shown in the help menu. 

## Command Help Properties
These properties will be used in the help menu
* name - Can either be a string or an array of names. First string will be main name
* example - Example text to add to the help menu
* description - Description of what the command does
* usage - A usage syntax for the command. Will automatically prepend client prefix
* fields - An array of discord embed fields (format: `[{name,value}]`)
