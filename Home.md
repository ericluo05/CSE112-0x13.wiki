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
TODO
***
Testing
===
End-to-end testing with Nightwatch
---
* Launch local server first
 command: nightwatch / npm run e2e

Unit testing with Mocha
---
Blah

API testing with Postman
---
Blah