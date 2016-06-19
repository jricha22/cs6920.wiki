### AngularJS seed project

The web app code is all in the front_end folder.

This is based off of https://github.com/angular/angular-seed (see it if you want to see their instructions).

You will need to install node from https://nodejs.org/en/download/

Then in the front_end folder of the repo:

    npm install -g bower
    npm install -g grunt-cli
    npm install
    npm run update-webdriver


To run unit tests (first is continuos testing, second is single run of tests):

    npm test
    npm run test-single-run

To run end to end integration tests:

    npm run protractor


If you add a test that is not in a folder with the name 'view_something' or 'components_something' you will need to edit karma.conf.js with the new path for the test to be picked up.