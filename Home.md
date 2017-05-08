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
Before you push/commit, make sure that your code passes the following tests depending o
n what you are adding/modifying:
1. CSS - Stylelint Test,  run "npm run stylelint"
2. Javascript - ESLint Test, run "npm run eslint", this will fix some lintings for you, but not all
3. Running the command "gulp" will automatically run StyleLint, ESLint, generate API docs.

Unit Test - "npm test"
1. You will be able to see the coverage overview at the end of the test
2. You can see coverage per file by opening the coverage web page in"coverage/lcov-report/index.html"

**For API Test and End-to-End test, make sure to run the local server first through "npm start"
API Test - use Postman
End-to-End: use Nightwatch
has different variations
1. Chrome - "npm run e2e"
2. Firefox - "npm run e2e_ff" or "npm run e2e_firefox"
3. Safari - "npm run e2e_e2e_safari" **Mac Only
4. Edge - "npm run e2e_edge"  **Windows Only
5. Internet Explorer - "npm run e2e_ie" **Windows Only, Not available for Win 10.
1.Make sure you fix ALL the errors from Stylelint and ESLint, OTHERWISE TRAVIS_CI WON'T PASS and CodeClimate won't be happy
1.Make sure you fix ALL the errors from Stylelint and ESLint, OTHERWISE TRAVIS_CI WON'T PASS and CodeClimate won't be happy1.Make sure you fix ALL the errors from Stylelint and ESLint, OTHERWISE TRAVIS_CI WON'T PASS and CodeClimate won't be happy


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

***
Development
===
Updating UI elements in the front end
---





