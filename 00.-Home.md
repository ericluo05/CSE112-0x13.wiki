Project is built off existing [EmissaryWst](https://github.com/lelandtran/EmissaryWST/) repo

Working with the Github Repository
===


Must Know
---
1. Never develop on the master branch.
1. Always branch off of 'develop' when adding new features.
1. Submit pull requests against develop and have it code reviewed.
1. Merge into master when the develop branch has enough features and is stable. Master should **always** be stable.

Making feature branches
---
Start with the develop branch:

git checkout develop

Branch off of it with a new name. Name the branch after your feature:

git checkout -b my-new-feature

Making changes
---
1. Do your work as usual.
1. Commit early and commit often.
1. If needed, you can squash your commits.

Preparing for pull requests
---
Before you push/commit, make sure that your code passes the following linting test(s) depending o
n what you are adding/modifying:
1. Javascript - ( ESLint ) run "gulp lint:js", this will fix some lintings for you, but not all
2. Html - ( HtmlHint ) run "gulp lint:html"  
3. CSS - ( Stylelint )  run "gulp lint:css"
4. "gulp lint" will automatically perform all 3 linting tests

Make sure you fix ALL the errors.

Testings
1. run "gulp test" to run all three tests (unit, api, routing).
2. individual tests are unit -> "gulp mocha:unit", api-> "gulp mocha:api", routing->"gulp mocha:route"
3. You can generate coverage data and view them in coverage/lcov-report after running either "npm test" or "gulp coverage" command.


1. To ensure a smooth merge into develop, you want to either merge the develop branch into your feature branch, or rebase your feature branch on top of develop. For a cleaner looking git graph, we'll rebase: git rebase develop
1. If there are any merge conflicts (which can be viewed with git status), manually resolve the conflicts with your editor of choice.
1. Once all is done, commit and push to your branch.

Pull requests:
---
1. Now that your branch on the remote repository, you can submit a pull request against develop. Click on the branch to open it, and then click pull request.
1. Set the base to develop, and the compare to be your feature branch.
1. Submit the PR and wait for sufficient code reviews.
1. If any changes are requested by team members, fix them and push again.
1. If all is well, one person can just merge it into develop by clicking merge on Github.


