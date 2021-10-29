Custom events can be ran before core events (if there are any) and after core events. Custom before events, and core events can cancel the next in line event if they resolve a promise with the value of `true`. (Example: `resolve(true)`)

# Syntax
```js
import Event from '../src/types/Event.js'

// Export any additional intents this event requires to run. Merged with all other, including env-added intents
export const INTENTS = Intents.FLAGS.GUILD_MESSAGES | Intents.FLAGS.DIRECT_MESSAGES

export default class extends Event {
    // Called when the bot is completely ready, everything is loaded & registered
    async ready() {

    }

    async before() {
        return false;
    }

    after() {

    }
}
```

You only need one of the methods - either before() or after(), or both if you wish. The before event must return a promise.
Parent fields that are accessible are: `this.client` and `this.logger`