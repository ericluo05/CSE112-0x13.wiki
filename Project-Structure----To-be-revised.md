## Overview
```
├── README.md             - README
|                           
├── newrelic.js           - New Relic settings for app health monitoring
├── package.json          - Application dependencies 
|
├── client/               - Front end files 
├── config/               - config files for packages (jsdoc, nightwatch etc)
├── coverage/             - test coverage web pages, generate through "gulp api" command 
├── dist/                 - distribution folder(minify css, uglify html etc), generated through "gulp build" command 
├── doc/                  - contains generated jsdoc / apiDoc documentation
├── drivers/              - contains drivers for add-on (just nightwatch / saucelab proxy right now)
├── gulp/                 - automation gulp scripts for build and testing 
├── server/               - Back end files, main application, routings
├── test/                 - test files
└── utility/              - miscellaneous files

```
## Client 
```
├── .eslintrc.js         - eslint rules for client folder
|
├── html/                - html files
├── images/              - image files
├── js/                  - javascript files
|    └── js_lib/         - js library / vendor files
├── stylesheets/         - css files
|    └── lib/            - css library / vendor files + fonts
└── views/               - ejs files
```
## Doc
```
├── api/                 - api documentation using apiDoc
└── lib-doc/             - server js documentation using JSDoc
```

## Server
```
├── .eslintrc.js         - eslint rules for server folder
├── app.js               - Gets all routes with `requires('./routes')`
|
├── config/              - Configuration files for database, schemas, and logs
├── data/                - put data files here, ex: data for testing phone number validation
├── lib/                 - library / general purpose js files 
├── models/              - Database schema
├── notifications/       - Non-functional; sends email and sms notifications
├── routes/              - Folder containing routes 
└── socket/              - Updates patient queue in real time with socket.io
```

## Test
```
├── .eslintrc.js         - eslint rules for test folder
|
├── api/                 - api tests using supertest
├── e2e/                 - e2e tests using nightwatch
├── route/               - was meant for quick check that all pages are accessible 
└── unit/                - unit test
```

