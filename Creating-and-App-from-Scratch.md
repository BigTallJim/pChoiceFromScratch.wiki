Because Owen told us to, we are creating an app from scratch, we plan to start with a JS application, with all the tests, and maybe add in some React at a later date.

1. Created project Repository
1. Decided to use JARN rather than NPM to install the node components
1. Ran 'YARN add --dev JEST'  This added JEST to the package.json in the dev section, and brought in all the node modules.
1. Manually added the following 
```
  "scripts": {
    "test":"jest"
  }
```
This means that jest will be run when we type YARN TEST into the console.  Anything in scripts creates commands which can be run, the "test" bit is what you choose 
1. We created a sum.test.js file with a simple test in it, to prove the JEST framework is working.  Note the file has to be called   xxxx.test.js or JEST won't find it.
```
const sum = require('./sum');

test('add 1 and 2 to give 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```
You can also create a folder called "__tests__" and JEST will run all the tests in this folder, no matter what they are called. 

1. We decided that we wanted our code to use import and export rather than require, as this is the ES6 recommended way.  this broke our tests straight away, as import and export are not supported by node.  To fix this, we needed to install Babel, so ran 'YARN add --dev babel-cli' and 'YARN add --dev babel-preset-env', again both are dev dependencies (as we only need it in our tests for now, this might change).  This fixed the testing problem... ie 'YARN TEST' now works.

1. We also created a .babelrc file with the following in
```
{
  "presets": ["env"]
}
```

1. Using this page for reference - "https://jestjs.io/docs/en/getting-started" we have run the "yarn global add jest" because we would like to run Jest commands such as init directly from the terminal.

1. We then ran "jest --init" to set up our project to use Jest for testing.
1. We followed the instructions on the Jest setup website, and installed "yarn add --dev babel-jest @babel/core @babel/preset-env"

Simple Testing
We wrote a simple Yarn test

```
const fs = require('fs');
const path = require('path');
const html = fs.readFileSync(path.resolve(__dirname, '../location.html'), 'utf8');

test('title of component is Location', () => {
    expect(html).toContain("Location");
});
```
If failed, and a little google search found out that we needed to update .babelrc to the following
```
"presets": ["@babel/preset-env"]
```


