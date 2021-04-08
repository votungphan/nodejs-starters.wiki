## Jest Testing Framework Integration

As specified in the [**Jest**](https://jestjs.io/) website, **Jest is a delightful JavaScript Testing Framework with a focus on simplicity**. You can easily find helpful resources from the Jest community. Following is a very basic sample of the Jest configuration file for testing your Express application, [**jest.config.js**](https://github.com/votungphan/nodejs-starters/blob/main/jest.config.js):

```bash
# Install Jest and SupperTest
% npm install jest ts-jest @types/jest --save-dev
# Install great Jest reporters
% npm install jest-html-reporters jest-junit jest-stare --save-dev
# Initialize a jest.config.js then update to support TypeScript
% npx jest --init
```

## SupperTest Integration

Following is a sample Jest test coding file which use [**SupperTest**](https://github.com/visionmedia/supertest) module for testing HTTP over your application, [**test/jest/home.test.ts**](https://github.com/votungphan/nodejs-starters/blob/main/test/jest/home.test.ts):

```bash
# Install SupperTest
% npm install supertest @types/supertest --save-dev
```

## Testing Your Express Application

```bash
# Run Jest test
% npx jest --forceExit --coverage --verbose
# Run Jest test with watch mode
% npx jest --forceExit --coverage --verbose --watch
```

As recommended, Jest test coding files are organized under **test/jest/** directory and all Jest test reports will be generated under **reports/jest/** directory as defined in the Jest configuration, [jest.config.js](https://github.com/votungphan/nodejs-starters/blob/main/jest.config.js):

- A sample Jest test report with failed checks:
![Jest Test Failed Report](https://github.com/votungphan/nodejs-starters/blob/main/docs/images/JestTestFailedReport.png)
- A sample Jest test report with passed checks:
![Jest Test Failed Report](https://github.com/votungphan/nodejs-starters/blob/main/docs/images/JestTestPassedReport.png)
- A sample Jest test coverage report through the Jest-Stare reporter:
![Jest Test Failed Report](https://github.com/votungphan/nodejs-starters/blob/main/docs/images/JestStareCoverage.png)
