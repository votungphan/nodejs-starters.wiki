# **Recommended Project Directory Structure**

There are many great recommendations out there and you can select one of them for your project. The Starter kit recommends to follow the **[MVC Design Pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)** for the web application development project.

```bash
% tree ./
dist/
test/
├── jest/
│   └── home.test.ts
src/
├── config/
│   └── nodemon.json
├── controllers/
│   └── home.ts
├── util/
│   ├── logger.ts
│   ├── secrets.ts
│   └── session.ts
├── views/
│   ├── home/
│   │   ├── home.css
│   │   └── home.eta
│   └── partials/
│       ├── footer.eta
│       ├── head.eta
│       ├── header.eta
│       └── layout.eta
├── app.ts
└── server.ts
```

Following illustrates the use cases for each directory as recommended above:
- **dist/**: This directory is to contain the compiled code of the application.
- **test/**: This directory contains tests of the application.
> - jest/: This directory contains the Jest tests of the application.
- **src/**: This directory contains sources of your application. It follows the **MVC Design Pattern** and contains additional directories such as config/, ulti/ and lib/ for specific needs for the project.
> - models/, views/, controllers/: These directories are for the default controller, model or view directories.
> - config/: The application configuration directory.
> - ulti/: The application utility directory.
> - lib/: This directory is for common libraries or third party libraries which the application depends.
> - assets/: This directory is to contain additional static resources required for the application.