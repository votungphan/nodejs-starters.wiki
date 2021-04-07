# **Getting Started**

## **1.** Clone the repository and install npm dependencies and utilities:

```bash
# Clone to initialize a new project
% git clone https://github.com/votungphan/nodejs-starters.git new_node_express_app
% cd new_node_express_app
# Remove the git remote
% rm -rf .git
# Install dependencies and utilities
% npm install
```

## **2.** Create a GitHub repository for your new_node_express_app project:

Follow the [GitHub Getting started Guide](https://docs.github.com/en/github/getting-started-with-github/create-a-repo) to create a new GitHub repository for your new_node_express_app and add the URL for the remote repository where your local repository will be pushed.

```bash
% git remote add origin https://github.com/<Your-GitHub>/<Your-Project-Repository>.git
# Use the command to verify the remote URL of your project
% git remote -v
```

## **3.** Execute the built-in script to load a sample page of the Starter:

Generic scripts are configured in the **[package.json](./package.json)** file. However, you might customize for your style or your specific demand.

```json
"scripts": {
   "clean": "rm -rf dist/** reports/**",
   "eslint": "npx eslint '**/*.{js,jsx,ts,tsx}'",
   "eslint:fix": "npx eslint '**/*.{js,jsx,ts,tsx}' --fix",
   "test:jest": "npx jest --forceExit --coverage --verbose",
   "watch:jest": "npx jest --forceExit --coverage --verbose --watch",
   "build:tsc": "npx tsc",
   "watch:ts": "npx cross-env SAFE_ENV=true nodemon --config src/config/nodemon.json --inspect src/server.ts",
   "watch:js": "npm run build:tsc && npx cross-env SAFE_ENV=true nodemon --config src/config/nodemon.json --inspect dist/server.js",
   "server:ts": "npx cross-env SAFE_ENV=true ts-node src/server.ts",
   "server:js": "npm run build:tsc && npx cross-env SAFE_ENV=true node dist/server.js"
},
```

```bash
# Execute following command to load the starter
% npm run watch:ts
```

The following Home page is built with the **[Eta template engine](https://eta.js.org/)** from the **[Bootstrap v5.0](https://getbootstrap.com/docs/5.0/getting-started/download/)** starter template: ![Home Page](./docs/images/Home.png)