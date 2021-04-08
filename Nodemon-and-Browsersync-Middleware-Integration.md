## **Nodemon** Integration


[**Nodemon**](https://github.com/remy/nodemon) is a useful tool for restarting the Node.js based application automatically whenever files change in the configured directories and here is the basic Nodemon configuration, [**src/config/nodemon.json**](https://github.com/votungphan/nodejs-starters/blob/main/src/config/nodemon.json)

```bash
npm install nodemon --save-dev
# Execute Nodemon on the TypeScript application
npx nodemon --config src/config/nodemon.json --inspect src/server.ts
# Execute Nodemon on the JavaScript built version application
npx nodemon --config src/config/nodemon.json --inspect dist/server.js
```

## **Browsersync** Integration

[**BrowserSync**](https://github.com/BrowserSync/browser-sync) is a great tool to keep multiple browsers & devices in sync when building websites. I personally think the **BrowserSync** works like a charm although its document is not clear for getting started.

In order to integrate BrowserSync to use with your application, it is necessary to register the 


```
ypescript 
```bash
# I recommends to install as the dev dependencies
npm install browser-sync @types/browser-sync --save-dev
# Execute Nodemon to open the application in the default Browser automatically
npx nodemon --config src/config/nodemon.json --inspect src/server.ts
```