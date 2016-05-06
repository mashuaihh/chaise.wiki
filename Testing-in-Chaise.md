##E2E tests
For now, we only have E2E tests in Chaise. E2E tests are automation tests that simulate a user interacting with the app and assert or expect the app would act correctly accordingly.

###Tools used
- **Protractor**: E2E framework tailored for AngularJS apps
- **Jasmine**: the way in which the automation tests are written
- **NPM**: to install necessary NodeJS packages
- **SauceLabs**: platform for executing E2E tests and record (in video) the testing results
- **Travis CI**: to test automatically every time code is pushed to Github repo
- **Makefile**: to invoke NPM to install packages necessary for running tests and invoke Protractor (which will run the tests).

###Folder structure
```js
/chaise
    /node_modules
    ...
    /test
        /e2e
            /login
            /search //(where the e2e tests files are)
                00-sidebar.morefilter.spec.js //(the tests specs)
                01-sidebar.input.spec.js
                protractor.conf.js
            /record
            chaise.page.js //(page object for testing, google "page object pattern" for details)
    Makefile //(to conf Makefile)
    package.json //(conf file for NodeJS project, "test" command is specified here)
    .travis.yml //(conf file for Travis CI)
```

###Testing workflow
in the Chaise folder, invoke command
```sh
npm test
```
The "test" command specified in package.json (NodeJS conf file) will be executed, so command
```sh
make test
```
will be executed. Command specified in Makefile will then be executed, which will invoke Protractor to execute the tests.
```sh
protractor search/protractor.conf.js && record/protractor.conf.js
```
Usually Protractor will open a local server (and browsers) to execute the e2e tests. But because we want the tests to be executed on SauceLabs, lines below are added to protractor conf files.
```sh
sauceUser: process.env.SAUCE_USERNAME,
sauceKey: process.env.SAUCE_ACCESS_KEY,
```
These lines will set up credentials necessary to login SauceLabs and when detected, will execute these tests on SauceLabs. SauceLabs will then print the testing result on terminal and record the testing video on that account as well. When tests are finished, there will be a URL printed on terminal directing you to see the recorded results.

When the code is pushed to ISI repo, the existence of .travis.yml will run "npm test" command in Travis CI, which will trigger the testing chain specified above.

###