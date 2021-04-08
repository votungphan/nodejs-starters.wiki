## Node.js initialization, Express and TypeScript installation

```bash
# Install Node.js
% mkdir nodejs_starters && cd nodejs_starters
% npm init
# Install TypeScript
% npm install typescript ts-node @types/node --save-dev
% npx tsc --init
# Install Express for both JavaScript and TypeScript
% npm install express @types/express --save
```

Assuming you have already install Node.js globally, you can simply to follow the **[npm Getting Started guide](https://docs.npmjs.com/getting-started)** to make Node.js ready for your project. Doing similarly to initialize a **[TypeScript](https://www.typescriptlang.org/)** configuration file. You might need to make modification to customize for your project suite:

- Sample Node.js package file: [package.json](https://github.com/votungphan/nodejs-starters/blob/main/package.json)
- Sample TypeScript configuration file: [tsconfig.json](https://github.com/votungphan/nodejs-starters/blob/main/tsconfig.json)

## ESLint, Prettier and Babel Integration

```bash
% npm install eslint eslint-plugin-import --save-dev
% npm install eslint-config-airbnb-base eslint-config-airbnb-typescript --save-dev
% npm install @typescript-eslint/parser @typescript-eslint/eslint-plugin --save-dev
% npm install prettier eslint-plugin-prettier eslint-config-prettier --save-dev
% npm install @babel/core @babel/plugin-proposal-class-properties @babel/plugin-proposal-object-rest-spread --save-dev
% npm install @babel/preset-env --save-dev
% npm install babel-preset-airbnb @babel/eslint-parser @babel/eslint-plugin --save-dev
# Fill out prompts to initialize the ESLint configuration
% npx eslint --init
```

This is my personal style using **ESLint** for the code linter with **AirBnB** coding style, **Prettier** for the code formatter and **Babel** for the JavaScript compiler to enable using modern JavaScript. 

- Sample ESLint configuration files: [.eslintrc.js](https://github.com/votungphan/nodejs-starters/blob/main/.eslintrc.js) and [.eslintignore](https://github.com/votungphan/nodejs-starters/blob/main/.eslintignore)
- Sample Prettier configuration file: [.prettierrc.js](https://github.com/votungphan/nodejs-starters/blob/main/.prettierrc.js)
- Sample Babel configuration file: [.babelrc.js](https://github.com/votungphan/nodejs-starters/blob/main/.babelrc.js)

## The "Hello, World!' Express application

- Create the Node.js Express entry-point file, **src/app.ts**:
```typescript
// src/app.ts
import express from 'express';

const app = express();
app.get('/', (req, res) => {
   res.send('Express App: Hello, World!');
});

export default app;
```

- We’re ready to configure Express middleware modules and the simple route of our API, **src/server.ts**:
```typescript
// src/server.ts
import app from './app';

app.set('port', 3000);
const server = app.listen(app.get('port'), () => {
   console.log(
      'App is running at http://localhost:%d in %s mode',
      app.get('port'),
      app.get('env'),
   );
});

export default server;
```
- Execute below command to run the application, and afterward, open your http://localhost:3000/ to check your result
```bash
# Run the TypeScript app 
% npx ts-node src/server.ts
# Run the JavaScript built version app: 
% npx tsc && npx node dist/server.js
```