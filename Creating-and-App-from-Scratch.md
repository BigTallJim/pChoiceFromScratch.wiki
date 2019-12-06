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


