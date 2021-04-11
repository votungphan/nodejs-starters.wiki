
## The latest Bootstrap, [Bootstrap v5.0](https://getbootstrap.com/docs/5.0/getting-started/introduction/)

If you like to have a tool to help you to enhance the UI of your Node.js app, the **Bootstrap** front-end framework is for you. This article is to illustrate a very basic way to integrate Bootstrap into your Node.js Express application. It is very easy to start with a [**download**](https://getbootstrap.com/docs/5.0/getting-started/download/) of the Bootstrap v5.0 starter template. 

## The template engine, [Eta](https://github.com/eta-dev/eta)

There are many popular template engines for the Node.js Express application such as [**Ejs**](https://ejs.co/), [**Pug**](https://pugjs.org/api/getting-started.html) and [**Mustache**](https://www.npmjs.com/package/mustache). Even though the **Eta** template engine is very young, I'm personally a big fan of [**Eta**](https://eta.js.org/) as its advantages over other mature template engines.

The **Eta** template engine supports either JavaScript or TypeScript so it is just simply to install **Eta** template engine into your Node.js Express application as following command, and then you are able to use **Eta** in your application.

```bash
% npm install eta --save
```

## Style the App with the CDN Bootstrap and the Eta template engine

- Follow the **MVC** design pattern as discussed in the [**Project Directory Structure**](https://github.com/votungphan/nodejs-starters/wiki/%232.-Project-Directory-Structure) to organize **Eta** template files of your application views. For example, it is the **Home** page in this example:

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

## Support the offline mode with the npm Bootstrap

- **Bootstrap** and **JQuery** Installation:

```bash
% npm i bootstrap @types/bootstrap jquery @types/jquery --save
```

- TODO: step by step guide to add npm **Bootstrap** to your Express application
