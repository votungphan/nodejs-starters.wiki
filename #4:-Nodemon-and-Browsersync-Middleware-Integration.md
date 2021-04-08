## **Nodemon** Integration


[**Nodemon**](https://github.com/remy/nodemon) is a useful tool for restarting the Node.js based application automatically whenever files change in the configured directories and here is the basic Nodemon configuration, [**src/config/nodemon.json**](https://github.com/votungphan/nodejs-starters/blob/main/src/config/nodemon.json)

```bash
% npm install nodemon --save-dev
# Execute Nodemon on the TypeScript application
% npx nodemon --config src/config/nodemon.json --inspect src/server.ts
# Execute Nodemon on the JavaScript built version application
% npx nodemon --config src/config/nodemon.json --inspect dist/server.js
```

## **Browsersync** Integration

[**BrowserSync**](https://github.com/BrowserSync/browser-sync) is a great tool to keep multiple browsers & devices in sync when building websites. I personally think the **BrowserSync** works like a charm although its document is not clear for getting started.

```bash
# I recommends to install as the dev dependencies
% npm install browser-sync @types/browser-sync --save-dev
# Execute Nodemon to open the application in the default Browser automatically
% npx nodemon --config src/config/nodemon.json --inspect src/server.ts
```

Basically, in order to use BrowserSync together with Nodemon for your application, you need to use the proxy mode wrap your vhost with a proxy URL to view your sites. You can prefer my setup in the application server as below, [**src/server.ts**](https://github.com/votungphan/nodejs-starters/blob/main/src/server.ts), then afterwards, your default Browser would open automatically with your application whenever **Nodemon** is triggered becauses of files' change as in the **Nodemon** configuration, [**src/config/nodemon.json**](https://github.com/votungphan/nodejs-starters/blob/main/src/config/nodemon.json):

```typescript
// Update src/server.ts to use Browsersync
import browserSync from 'browser-sync';
import app from './app';

app.set('port', 3000);
const server = app.listen(app.get('port'), () => {
   browserSync({
      proxy: 'localhost:' + app.get('port'),
      files: ['./src/**.*'],
   });
   console.log(
      'App is running at http://localhost:%d in %s mode',
      app.get('port'),
      app.get('env'),
   );
   console.log('  Press CTRL-C to stop\n');
});

export default server;
```
