Production vs Development Configuration
===
The config file is located in server/config/config.js

Production Environment Configuration
===
Node Version
---
* Node version must support ES2015/ES6. The project uses Node v7.0 as of 06/02/2017.

Environment variables 
---
* The following environment variables must exist and set to correct value: 
* **NODE_ENV** - set to "production" to enable files compression (uglify html, minify image etc).
* **MONGODB_URL** or **MONGOLAB_URI** -  MongoDB database connection url to use. MONGODB_URL will be used if both exist. You can make a free 500MB MongoDB database with mlab at https://mlab.com/.
* [Optional] **PORT** - port number for the server, if not provided, 3000 will be used as default

Development Configuration
===
MongoDB
---
* Each dev is required to have a MongoDB server running locally.The server will try to establish connection to MongoDB databaes at mongodb://localhost:27017/team0x13 
* If a dev can't use local MongoDB server for whatever reason, they can also setup an environment variable called CUSTOMDB, and store the cloud database url in it.
