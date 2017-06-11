Keep anything that isn't a major bug/issue that team members or future teams may want to know here.

Notes:

* Heroku will only install packages from the "**dependencies**" packages, and not the "**devDependencies**" packages in package.json, thus everything used by gulp must be in dependencies. We do not know if this behaves similarly on all other hosts.