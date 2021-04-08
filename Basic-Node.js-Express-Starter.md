Following is the summary of basic steps to create the **Node.js Express Starter**. 

## Node.js initialization, Express and TypeScript installation for the project

```bash
# Install Node.js
mkdir nodejs_starters && cd nodejs_starters
npm init
# Install TypeScript
npm install typescript ts-node @types/node --save-dev
npx tsc --init
# Install Express for both JavaScript and TypeScript
npm install express @types/express --save
```

Assuming you have already install Node.js globally, you can simply to follow the **[npm Getting Started guide](https://docs.npmjs.com/getting-started)** to make Node.js ready for your project. Doing similarly to initialize a **[TypeScript](https://www.typescriptlang.org/)** configuration file. You might need to make modification to customize for your project suite:

- Sample Node.js package file: [package.json](https://github.com/votungphan/nodejs-starters/blob/main/package.json)
- Sample TypeScript configuration file: [tsconfig.json](https://github.com/votungphan/nodejs-starters/blob/main/tsconfig.json)

## ESLint, Prettier and Babel Integration

```bash
npm install eslint eslint-plugin-import --save-dev
npm install eslint-config-airbnb-base eslint-config-airbnb-typescript --save-dev
npm install @typescript-eslint/parser @typescript-eslint/eslint-plugin --save-dev
npm install prettier eslint-plugin-prettier eslint-config-prettier --save-dev
npm install @babel/core @babel/plugin-proposal-class-properties @babel/plugin-proposal-object-rest-spread --save-dev
npm install @babel/preset-env --save-dev
npm install babel-preset-airbnb @babel/eslint-parser @babel/eslint-plugin --save-dev
# Fill out prompts to initialize the ESLint configuration
npx eslint --init
```

This is my personal style using **ESLint** for the code linter with **AirBnB** coding style, **Prettier** for the code and **Babel** for the compiler to enable using modern JavaScript. 

- Sample ESLint configuration files: [.eslintrc.js](https://github.com/votungphan/nodejs-starters/blob/main/.eslintrc.js) and [.eslintignore](https://github.com/votungphan/nodejs-starters/blob/main/.eslintignore)
- Sample Prettier configuration file: [.prettierrc.js](https://github.com/votungphan/nodejs-starters/blob/main/.prettierrc.js)
- Sample Babel configuration file: [.babelrc.js](https://github.com/votungphan/nodejs-starters/blob/main/.babelrc.js)
