Logging dependency injection messages
-------------------------------------

By default, we are using `console.warn` to output some information messages like `deprecations`.

You can override our default logger and use your desired logger service.

```js
import winston from 'winston'

let container = new ContainerBuilder()
container.logger = winston
```

> Example made with [WinstonJS](https://github.com/winstonjs/winston) but feel free to use your desired logger library or your own logger service

### Your logger instance MUST implement `warn` method
