1. Run "**npm install**" to install all packages.
2. Install [**MongoDB**](https://www.mongodb.com/) and start it before starting local server.
3. Install gulp globally by running "**npm install gulp -g**"
4. Run "**gulp build**" to build the distribution folder, then run "**npm start**" to start the server.
Alternatively, simply run "**gulp dev**" (intended for development use), which will make the build, start the server,  auto-restart the server on script change (using nodemon), rebuild changed files and refresh active pages on any modification made to client folder (using browser-sync)