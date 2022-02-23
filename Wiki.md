# Quick Start
## Installation
```bash
npm i log-fns

```
## Basic Usage
```javascript
const { createLogger } = require('log-fns');

const logger = createLogger();

logger.info('Hello, log-fns!');
```

## Output
```bash
{"logLevel":"TRACE","message":"Hello, log-fns!","timestamp":"2022-02-23T03:06:35.206Z"}
```

# Abstract
`log-fns` is a simple lightweight logging library for JavaScript.

# Why?
Well, most of the time we are just logging to the console, and if that's all you are doing, `log-fns` is definitely for you.

Also, if you want to implement your own logging solution, this is a great starting point, as it is highly configurable and extensible.

# Features
* Easy to understand and use.
* Functional-style code with low cyclomatic complexity.
* No Object-Oriented/Imperative/Mutable coding is required.
* Tiny (~5KB unpacked).
* No runtime dependencies.
* Very customizable.

# Usage
## Concepts
## Setting the Log Level
## Using Custom Log Levels
## Customizing the Log Function Names
## Customizing the Log Format
## Customizing the Output 
