## ApiDoc
We use apiDoc to document our api.
Use gulp command "**gulp api**" to generate the documentation to viewable web pages into **doc/api** folder.

![](https://github.com/ericluo05/CSE112-0x13/blob/develop/utility/screenshots/api.PNG)

## JSDoc
We also use JSDoc for general purpose documentation of methods.
Use gulp command "**gulp doc**" to generate the web pages into **doc/lib-doc** folder.

![](https://github.com/ericluo05/CSE112-0x13/blob/develop/utility/screenshots/doc.PNG)

## Test Coverage
We use Istanbul to generate test coverage data.
Use gulp command "**gulp coverage**" to run all the tests and generate coverage to viewable web pages into **coverage/lcov-report** folder. 

Note that the coverage folder is ignored in .gitignore, so you'll have to run "**gulp coverage**" to generate the files locally.

Open index.html for an overview of the test coverage.
![](https://github.com/ericluo05/CSE112-0x13/blob/develop/utility/screenshots/coverage1.PNG)

Click individual file to see which line was never tested.
![](https://github.com/ericluo05/CSE112-0x13/blob/develop/utility/screenshots/coverage2.PNG)

