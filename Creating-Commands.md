# Traditional Commands

Traditional commands are the old-styled discord commands, where a specific prefix is used with a command name and any arguments. 
`;ban @mention [reason]` for example

These commands have some sugar-coating of flags, which are a predecessor of discord options. They are provided in a syntax like a linux terminal, such that `--thisisaflag=value` would be `flags = {'thisisaflag':'value'}`

```ts
import { Message, Client } from 'discord.js';
import Command, { FlagType, FlagList, CommandConfigOptions, CommandHelpOptions } from '../src/types/TraditionalCommand.js'
import Logger from '../src/Logger.js';

interface Flags extends FlagList {
    
}

export default class extends TraditionalCommand {
    // Will be created on startup, but before all commands are loaded. 
    constructor(client: Client, logger: Logger) {
        super(client, logger);
    }

    // Called when all commands, events, and modules are loaded and registered
    // this.core will also be available instead of using (core: Core) (one less import)
    ready(core: Core) {

    }

    // Called everytime the command is used
    // args[] contains a list of strings separated by spaces (";command apple sauce" -> ["apple", "sauce"])
    // flags is the result of the command parser, a KV list
    async run(msg: Message, args: string[], flags: FlagList) {

    }

    config(): CommandConfigOptions {
        return {
            usageIfNotSet: true,
            hideFlags: false,
            hidden: false
        }
    }

    help(): CommandHelpOptions {
        return {
            name: ["command"],
            description: '',
            usage: "command [arguments]"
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

# Slash Commands

```ts
import SlashCommand, { SlashCommandConfig, OptionResult, CommandInteraction, Client, Logger } from '../types/SlashCommand.js'

export default class extends SlashCommand {
    // Will be created on startup, but before all commands are loaded. 
    constructor(client: Client, logger: Logger) {
            super(client, logger)
    }

    // Called when all commands, events, and modules are loaded and registered
    // this.core will also be available instead of using (core: Core) (one less import)
    ready(core: Core) {

    }

    // Called everytime your slash command is used
    // 'options' is a cleaner interact.options that pulls values automatically from your slashConfig options
    async run(interact: CommandInteraction, options: OptionResult) {
        // Your code here
        const argument = options.getString("example", "defaultValue")
        const mySubCommand = options.subcommand
    }

    // The slash command configuration, See the type definition for more details
    slashConfig(): SlashCommandConfig {
        return {
            name: 'ping',
            description: "Ping pong",
            options: [{
                name: "example",
                type: "STRING",
                required: false
            }], //List of slash options, see SlashOption type 
            guilds: [], //A list of guild ids, if empty will become global
            forceRegister: false //Will bypass register cache and forcefully re-register everytime
        }
    }
 }
```

# Slash Traditional Commands

This is an intermediate between slash commands and traditional commands, such that it internally setups a default option 'args' which is just a string input, this is parsed just as it was a traditional command message.

The flags are not the same as traditional, and instead uses any optional options you add as a basis.

```ts
import SlashTraditionalCommand, { TraditionalConfig, CommandInteraction, Logger, Client, FlagList } from '../src/types/SlashTraditionalCommand.js';

export default class extends SlashTraditionalCommand {
    constructor(client: Client, logger: Logger) {
        super(client, logger)
    }

    // Called instead of .run(), contains the interaction, args, and flags.
    async execute(msg: CommandInteraction, args: string[], flags: FlagList) {
        msg.reply(`
            args: \"${args.join(' ')}\"
            flags: ${JSON.stringify(flags)}
        `)
    }

    config(): TraditionalConfig {
        return {
            showUsageIfNoArgs: true,
            name: 'testt',
            description: 'Testing traditional wrapper',
            usage: 'idk figure it out'
        }
    }

}
```
