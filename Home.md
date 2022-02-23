# Quick Start
Install `log-fns`
```bash
npm i log-fns

```
Usage
```javascript
const { createLogger } = require('log-fns');

const logger = createLogger();

logger.info('Hello, log-fns!');
```

Output
```bash
{"logLevel":"TRACE","message":"Hello, log-fns!","timestamp":"2022-02-23T03:06:35.206Z"}
```

# Abstract
`log-fns` is a simple lightweight logging library for JavaScript.

# Why another logger?
Well, most of the time we are just logging to the console, and if that's all you are doing, `log-fns` is for you.
It doesn't get much simpler in terms of usage and underlying code complexity.
If you want to do something more complicated that console logging, `log-fns` still may be for you depending on what you are trying to do, as it is extremely extensible.

