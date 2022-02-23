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

_Output_
```bash
{"timestamp":"2022-02-23T03:06:35.206Z","logLevel":"TRACE","message":"Hello, log-fns!"}
```

# Abstract
`log-fns` is a simple lightweight logging library for JavaScript.

# Why?
Well, most of the time we are just logging to the console, and if that's all you are doing, `log-fns` is probably for you.

Also, if you are implementing your own logging solution, this may be a solid starting point, as it is highly configurable and extensible.

# Features
* Easy to understand and use.
* Functional-style code with low cyclomatic complexity.
* No object-oriented/imperative/mutable coding is required.
* Tiny (~5KB unpacked).
* No dependencies.
* Very customizable.

# Configuration
## Log Level
A **log level** is conceptual threshold _below_ which no log output will occur, and _at_ or _above_ which, it will.

### Available Levels
These log levels are available by default in order from _most_ detailed or verbose, to _least_:
```javascript
['TRACE', 'DEBUG', 'INFO', 'WARN', 'ERROR', 'FATAL']
```
The default log level is `INFO`, which means any messages associated with the `TRACE` OR `DEBUG` levels will not be output, and all others will.

### Configuring the Log Level
```javascript
const logger = createLogger({ logLevel: 'DEBUG' });
logger.debug(`Today is ${new Date()}`);
```
_Output_
```bash
{"timestamp":"2022-02-23T05:08:08.451Z","logLevel":"DEBUG","message":"Today is Tue Feb 22 2022 21:08:08 GMT-0800 (Pacific Standard Time)"}
```

## Custom Log Levels
## Customizing the Log Function Names
## Customizing the Log Format
## Customizing the Output 
