For now, we only have E2E tests in Chaise. E2E tests are automation tests that simulate a user interacting with the app and assert or expect the app would act correctly accordingly.

Tools used
Protractor - E2E framework tailored for AngularJS apps
Jasmine - the way in which the automation tests are written
SauceLabs - platform for executing E2E tests and record (in video) the testing results
Travis CI - to test automatically every time code is pushed to Github repo
Make - edit Makefile to compile the project and invoke the tests