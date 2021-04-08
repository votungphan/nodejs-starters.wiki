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