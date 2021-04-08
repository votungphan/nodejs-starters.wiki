## **Pino** Node.js Logger Integration

The most mature module for the Node.js application logger is [**winston**](https://github.com/winstonjs/winston) module. However, I'm personally a big fan of [**pino**](https://github.com/pinojs/pino) module as it's Very low overhead Node.js logger. My recommendation is to use [**pino-multi-stream**](https://github.com/pinojs/pino-multi-stream) to custom the Logger for Node.js application.

```bash
# Install pino into the app dependencies
% npm install pino-pretty pino-multi-stream @types/pino-multi-stream --save
```
## Node.js Logger Customization

There are many good way to custom your Node.js logger. Following is a basic sample to illustrate how easy to customize the Node.js logger for supporting multi-levels logging into both the standard stdout and the file system. You can find the full source code of the logger, [**src/util/logger.ts**](https://github.com/votungphan/nodejs-starters/blob/main/src/util/logger.ts), then afterward, you can import to use the logger in your application to avoid the eslint no-console failures from your source code.

```typescript
// file: src/util/logger.ts
import fs from 'fs';
import pinoms from 'pino-multi-stream';

const streams: pinoms.Streams = [
   { stream: pinoms.prettyStream() },
   { stream: fs.createWriteStream('../../logs/logger.log', { flags: 'a' }) },
];
const logger = pinoms({ streams, level: logLevel });

export default logger;
```
## Further customization to enable the logging rotation

- TODO: implement logging rotation as the extend of Writable from stream
- REF: https://www.npmjs.com/package/rotating-file-stream
