Custom events can be ran before core events (if there are any) and after core events. Custom before events, and core events can cancel the next in line event if they resolve a promise with the value of `true`. (Example: `resolve(true)`)

# Syntax
```js
import Event from '../src/types/Event.js'
export default class extends Event {
    before() {
        return new Promise((resolve,reject) => {
            resolve(false)
        })
    }
    after() {
    }
}
```

You only need one of the methods - either before() or after(), or both if you wish. The before event must return a promise.
Parent fields that are accessible are: `this.client` and `this.logger`