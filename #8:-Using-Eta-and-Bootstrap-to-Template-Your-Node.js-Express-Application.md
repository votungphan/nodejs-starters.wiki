
## The latest Bootstrap, [Bootstrap v5.0](https://getbootstrap.com/docs/5.0/getting-started/introduction/)

If you like to have a tool to help you to enhance the UI of your Node.js app, the **Bootstrap** front-end framework is for you. This article is to illustrate a very basic way to integrate Bootstrap into your Node.js Express application. It is very easy to start with a [**download**](https://getbootstrap.com/docs/5.0/getting-started/download/) of the Bootstrap v5.0 starter template. 

## The template engine, [Eta](https://github.com/eta-dev/eta)

There are many popular template engines for the Node.js Express application such as [**Ejs**](https://ejs.co/), [**Pug**](https://pugjs.org/api/getting-started.html) and [**Mustache**](https://www.npmjs.com/package/mustache). Even though the **Eta** template engine is very young, I'm personally a big fan of [**Eta**](https://eta.js.org/) as its advantages over other mature template engines.

The **Eta** template engine supports either JavaScript or TypeScript so it is just simply to install **Eta** template engine into your Node.js Express application as following command, and then you are able to use **Eta** in your application.

```bash
% npm install eta --save
```

## Style the App with the CDN Bootstrap and the Eta template engine

- Follow the **MVC** design pattern as discussed in the [**Project Directory Structure**](https://github.com/votungphan/nodejs-starters/wiki/%232.-Project-Directory-Structure) to organize **Eta** template files of your application views. For example, it is the **Home** page view in this example:

```bash
% tree src/views/

src/views/
├── home/
│   ├── home.css
│   └── home.eta
└── partials/
    ├── footer.eta
    ├── head.eta
    ├── header.eta
    └── layout.eta
```

- Create the [**src/views/partials/head.eta**](https://github.com/votungphan/nodejs-starters/blob/main/src/views/partials/head.eta):
```html
<head>
   <meta charset="utf-8" />
   <meta name="viewport" content="width=device-width, initial-scale=1" />
   <meta name="Phan Vo" content="Bootstrap Home Page" />
   <meta name="generator" content="Hugo 0.82.0" />
   <title>Starter Template · Bootstrap v5.0</title>
   <link rel="canonical" href="https://getbootstrap.com/docs/5.0/examples/starter-template/" />
   <!-- Bootstrap core CSS -->
   <link
      rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta3/dist/css/bootstrap.min.css"
      integrity="sha384-eOJMYsd53ii+scO/bJGFsiCZc+5NDVN2yr8+0RDqr0Ql0h+rP48ckxlpbzKgwra6" crossorigin="anonymous"
   />
   <!-- Custom styles for this template -->
   <link href="home.css" rel="stylesheet" />
</head>
```

- Create [**src/views/partials/header.eta**](https://github.com/votungphan/nodejs-starters/blob/main/src/views/partials/header.eta):

```html
<header class="d-flex align-items-center pb-3 mb-5 border-bottom">
   <a
      href="/" class="d-flex align-items-center text-dark text-decoration-none" >
   <svg
      xmlns="http://www.w3.org/2000/svg"
      width="40" height="32" class="me-2" viewBox="0 0 118 94" role="img" >
   <title>Bootstrap</title>
   <path
      fill-rule="evenodd" clip-rule="evenodd"
      d="M24.509 0c-6.733 0-11.715 5.893-11.492 12.284.214 6.14-.064 14.092-2.066 20.577C8.943 39.365 5.547 43.485 0 44.014v5.972c5.547.529 8.943 4.649 10.951 11.153 2.002 6.485 2.28 14.437 2.066 20.577C12.794 88.106 17.776 94 24.51 94H93.5c6.733 0 11.714-5.893 11.491-12.284-.214-6.14.064-14.092 2.066-20.577 2.009-6.504 5.396-10.624 10.943-11.153v-5.972c-5.547-.529-8.934-4.649-10.943-11.153-2.002-6.484-2.28-14.437-2.066-20.577C105.214 5.894 100.233 0 93.5 0H24.508zM80 57.863C80 66.663 73.436 72 62.543 72H44a2 2 0 01-2-2V24a2 2 0 012-2h18.437c9.083 0 15.044 4.92 15.044 12.474 0 5.302-4.01 10.049-9.119 10.88v.277C75.317 46.394 80 51.21 80 57.863zM60.521 28.34H49.948v14.934h8.905c6.884 0 10.68-2.772 10.68-7.727 0-4.643-3.264-7.207-9.012-7.207zM49.948 49.2v16.458H60.91c7.167 0 10.964-2.876 10.964-8.281 0-5.406-3.903-8.178-11.425-8.178H49.948z"
      fill="currentColor" ></path>
   </svg> <span class="fs-4">Starter template</span> </a>
</header>
```

- Create [**src/views/partials/footer.eta**](https://github.com/votungphan/nodejs-starters/blob/main/src/views/partials/footer.eta)

```html
<footer class="pt-5 my-5 text-muted border-top">
   Created by the Bootstrap team and updated by <%= it.author %> &middot; &copy; 2021
</footer>
```

- Create the most important part of the template [**src/views/partials/layout.eta**](https://github.com/votungphan/nodejs-starters/blob/main/src/views/partials/layout.eta). Be noted that this example uses **async** and **await** in the templates with the **async** mode specified in the Eta configuration in your application:

> - "**<%~ await includeFile('./head') %>**" to specify the **head.eta** template
> - "**<%~ await includeFile('./header') %>**" to specify the **header.eta** template
> - "**<%~ await it.body %>**" to specify the body contents
> - "**<%~ await includeFile('./footer', {author: it.name}) %>**" to specify the **footer.eta** template with a new **author** variable defined

```html
<!DOCTYPE html>
<html lang="en">
   <%~ await includeFile('./head') %>
   <body>
      <div class="col-lg-8 mx-auto p-3 py-md-5">
         <%~ await includeFile('./header') %>
         <%~ await it.body %>
         <%~ await includeFile('./footer', {author: it.name}) %>
      </div>
      <script
         src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta3/dist/js/bootstrap.bundle.min.js"
         integrity="sha384-JEW9xMcG8R+pH31jmWH6WWP0WintQrMb4s7ZOdauHnUtxwoG2vI5DkLtS3qm9Ekf"
         crossorigin="anonymous"
      ></script>
   </body>
</html>
```

- Create the template of the **Home** page view [**src/views/home/home.eta**](https://github.com/votungphan/nodejs-starters/blob/main/src/views/home/home.eta):

> - "**<% layout('../partials/layout') %>**" to specify the layout template to be used for rendering the Home page view
> - "**<% it.reasons.forEach(function(reasonItem){%>**" to illustrate how to use **Loops** in the **Eta** template

```html
<% layout('../partials/layout') %>
<!-- Content of the Home page -->
<h1>Get started with Bootstrap</h1>
<h1>Get started with Eta</h1>
<h2>Why Eta in summary:</h2>
   <% it.reasons.forEach(function(reasonItem){%>
      <li><%= reasonItem %></li>
   <% }) %>
```

- Create the **Controller** for the **Home** page, [**src/controllers/home.ts**](https://github.com/votungphan/nodejs-starters/blob/main/src/controllers/home.ts):

```typescript
import { Request, Response } from 'express';

const home = (req: Request, res: Response): unknown => {
   // return res.status(200).send('From Express App: Hello, World!');
   return res
      .status(200)
      .set('cache-control', 'no-store')
      .render('home/home', {
         title: 'Home',
         name: 'Phan Vo',
         favorite: 'Eta',
         reasons: ['Fast', 'Lightweight', 'Simple', 'EJS compatible', 'Fun'],
      });
};

export default home;
```

- Add **Eta** template with CDN **Bootstrap** into the Express application, [**src/app.ts**](https://github.com/votungphan/nodejs-starters/blob/main/src/app.ts):

```typescript
import express from 'express';
import * as eta from 'eta';
import * as homeController from './controllers/home';

eta.configure({ cache: false, async: true });
const app = express();
app.set('views', 'src/views');
app.engine('.eta', eta.renderFileAsync); // Eta async mode
app.set('view engine', 'eta');
app.set('view cache', false);
app.get('/', homeController.default);

export default app;
```

- Execute the following command to review how your **Homepage** view looks like:

```bash
% npm run watch:ts
```

![Home page](https://github.com/votungphan/nodejs-starters/blob/main/docs/images/Home.png)

## Support the offline mode with the npm Bootstrap

- **Bootstrap** and **JQuery** Installation:

```bash
% npm i bootstrap @types/bootstrap jquery @types/jquery --save
```

- TODO: step by step guide to add npm **Bootstrap** to your Express application
