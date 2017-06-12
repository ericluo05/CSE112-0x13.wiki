This is for minor unfix-able environmental issues that may come up in future builds.
Notes:

* Heroku will only install packages from the "**dependencies**" packages, and not the "**devDependencies**" packages in package.json, thus everything used by gulp must be in dependencies. We do not know if this behaves similarly on all other hosts.