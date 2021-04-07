Following is the summary of basic steps to create the **Node.js Express Starter**. 

## Node.js initialization, Express and TypeScript installation for the project

Assuming you have already install Node.js globally, you can simply to follow the **[npm Getting Started guide](https://docs.npmjs.com/getting-started)** to make Node.js ready for your project. You can either hit ENTER to accept the defaults or specify your customs for your project and the **package.json** of the project will be generated:
```bash
mkdir nodejs_starters && cd nodejs_starters
npm init
```

In other to use TypeScript as the programing language for the project, you need to install **[TypeScript](https://www.typescriptlang.org/)** and its relatives and then fill out the prompts to initialize a **tsconfig.json**:
```bash
npm install typescript ts-node @types/node --save-dev
npx tsc --init
```

Now you need to install Express in the project directory and save it into the application dependencies:
```bash
npm install express @types/express --save
```

## ESLint, Prettier and Babel installation

```bash
npm install eslint eslint-plugin-import --save-dev
npm install eslint-config-airbnb-base eslint-config-airbnb-typescript --save-dev
npm install @typescript-eslint/parser @typescript-eslint/eslint-plugin --save-dev
npm install prettier eslint-plugin-prettier eslint-config-prettier --save-dev
npx eslint --init
```
```bash
npm install @babel/core @babel/plugin-proposal-class-properties @babel/plugin-proposal-object-rest-spread --save-dev
npm install @babel/preset-env --save-dev
npm install babel-preset-airbnb @babel/eslint-parser @babel/eslint-plugin --save-dev
```