Gulp  - "gulp <task>"
---
1. Linters
* lint:js - lint javascript files 
* lint:html - lint html files in public/html
* lint:css - lint css files in public/css
* lint -  performs lint:js, lint:html and lint:css

2. Tests
* mocha:unit - units tests in test/unit_test
* mocha:route - routing tests in test/route_test
* mocha:api - api tests in test/api_test
* test - run all mocha:* tests without generating code coverage info
* coverage - run all tests and generate coverage info in console, can also view them in coverage/lcov-report

3. API Doc Generation
* Generated files are in doc/

4. Babel Transpilation
* build_clean - clear files in public/js
* build - clear files in public/js and compile ES6 files in public/js_es6 to ES5 files and place them in public/js


npm commands - "npm run <command>"
---
* start - start server
* test - run unit/api/routing tests and generate code coverage data, to see the data in the console, use "npm run coverage", or view them in coverage/lcov-report/index.html
* coverage - show coverage data in the console
* e2e_chrome - run e2e tests on Chrome
* e2e_ff - run e2e tests on Firefox
* e2e_safari - run e2e tests on Safari
* e2e_edge - run e2e tests on Microsoft Edge
* e2e_ie - run e2e tests on Internet Explorer
* e2e_windows - run e2e tests on Chrome, Firefox, and Edge
* e2e_mac - run e2e tests on Chrome, Firefox, and Safari

---
Feel free to add commands/gulp dependencies to improve your workflow (browser-sync, nodemon etc).
