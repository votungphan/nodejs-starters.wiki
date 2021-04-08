## Uses same environment variables across platforms with **cross-env**

The [**cross-env**](https://github.com/kentcdodds/cross-env) module works like a charm to support your team working on the same project from different platforms such as Windows vs MacOS which have the difference in how these platforms utilize environment variables.

```bash
% npm install cross-env --save-dev 
```

After the installation, you can specify the environment variables as below example of specifying **SAFE_ENV=true** environment variable from either Windows CMD or MacOS terminal

```bash
% npx cross-env SAFE_ENV=true nodemon --config src/config/nodemon.json --inspect src/server.ts
```

## Loads environment variables to the Node.js **process.env** with **dotenv**

Working with environment variables which are external to our application is a great way to manage different configurations of your Node.js application from the codebase and separating the configurations could help to easily deploy our applications into different environments or platforms. In order to be better to manage environment variables for the Node.js application, the [**dotenv**](https://github.com/motdotla/dotenv) module does a simple task to load environment variables defined in a file to the process.env available in Node.js

```bash
% npm install dotenv --save
```

There are many different approaches to use the **dotenv** to manage environment variables for the Node.js project. Following is my recommended approach to safely manage environment variables for our Node.js project. You can prefer into the full source code, [**src/util/secrets.ts**](https://github.com/votungphan/nodejs-starters/blob/main/src/util/secrets.ts):

- SAFE_ENV=true to specify loading the environment variables from **.env.example** file, mostly with the development mode.
- SAFE_ENV=false to specify loading the environment variables from **.env** file for testing with the real environment variables. 

```typescript
// src/util/secrets.ts
import dotenv from 'dotenv';
import logger from './logger';

const { SAFE_ENV } = process.env;

if (!SAFE_ENV && prodENV) {
   logger.info('Using .env for the %s mode with SAFE_ENV as %s', ENVIRONMENT, SAFE_ENV);
   dotenv.config({ path: pathProdENV });
} else if (SAFE_ENV && safeENV) {
   logger.info('Using .env.example for the %s mode with SAFE_ENV=%s', ENVIRONMENT, SAFE_ENV);
   dotenv.config({ path: pathSafeENV });
} else {
   logger.info('Neither .env nor .env.example file is specified');
}

export const { MONGODB_URI } = process.env;
export const { MONGODB_NAME } = process.env;
export const { MONGODB_SESSION } = process.env;
export const { SESSION_SECRET } = process.env;
```

## Validate important environment variables before using in the application codebase

- TODO: need to validate required environment variables
- Example: SESSION_SECRET is required if MONGODB_URI specified