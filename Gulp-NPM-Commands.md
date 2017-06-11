Gulp  - "gulp <task>"
---
example usage: gulp lint:js

Linters
--
* **lint:js** - lint all javascript files in client/server/tests folders 
* **lint:js:frontend** - lint all javascript files in client folder
* **lint:js:backend** - lint all javascript files in server folder
* **lint:js:test** - lint all javascript files in test folder
* **lint:html** - lint html files in public/html
* **lint:css** - lint css files in public/css
* **lint** -  performs lint:js, lint:html and lint:css
* Caveat: [No, this is not a command] **lint:js** is using eslint, and it is kinda broken in that it'll ignore files when not specified to be ignored, although **Webstorm** and **Code Climate** will still be able to detect these linting errors. client/test folder has a file called **.eslintrc.js** which configures individual linting rules for each folder that overwrites the rule from **.eslintrc.js** in root.

Tests
--
* **mocha:unit** - units tests in test/unit_test
* **mocha:route** - routing tests in test/route_test
* **mocha:api** - api tests in test/api_test
* **test** - run all mocha:* tests without generating code coverage info
* **coverage** - run all tests and generate coverage info in console, can also view them in coverage/lcov-report

Documentation
--
* **doc** - generate documentation for Javascript files in server/ to  doc/lib-doc
* **api** - generate api documentation for files in server/routes/ to doc/api

Builds
--
* **build_clean** - delete build folder
* **build** - make/update build folder by copying files from client folder, it uses envirnoment variable **NODE_ENV** to distinguish production/development environment, and will compress files if **NODE_ENV** is production. Refer to **Production vs Development** wiki page for more info.

Development Utility
--
* **dev** - update (doesn't run build_clean) build folder and start browser-sync and nodemon.
* **dev:backend** - automatically restart server when modifications are made to files in the server folder
* **dev:frontend** - currently same as **dev**

npm commands - "npm run <command>" 
---
* **start** - start server
* **test** - run unit/api/routing tests and generate code coverage data, to see the data in the console, use "npm run coverage", or view them in coverage/lcov-report/index.html
* **coverage** - show coverage data in the console
* **e2e_chrome** - run e2e tests on Chrome
* **e2e_ff** - run e2e tests on Firefox
* **e2e_safari** - run e2e tests on Safari
* **e2e_edge** - run e2e tests on Microsoft Edge
* **e2e_ie** - run e2e tests on Internet Explorer
* **e2e_windows** - run e2e tests on Chrome, Firefox, and Edge
* **e2e_mac** - run e2e tests on Chrome, Firefox, and Safari

---
Feel free to add commands/gulp dependencies to improve your workflow (browser-sync, nodemon etc).
