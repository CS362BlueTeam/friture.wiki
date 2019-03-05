# Team Blue CS 362 Project

## Contributing

1. Create an [issue](https://github.com/cs361fall2018/project-team-12/issues) in Github if one does not already exist that gives a brief description of the changes you plan to implement

2. Create a new branch based off of the most recent version of `master` and publish the branch on Github:

   ```shell
   $ git checkout master
   $ git pull origin master
   $ git checkout -b issue-[issue number]-[short-description-of-issue]
   $ git push -u origin HEAD
   ```

3. After implementing your changes and doing some testing, create a pull request against `master` in Github.

4. Address any merge conflicts in the pull request by either using Github's online editor or from the command line:

   ```shell
   $ git checkout [your-branch-name]
   $ git merge master
   ```

   Find and address any merge conflicts using a text editor to complete the merge.

5. Request a review from one or more team members.

6. Make any necessary fixes after team member(s) have finished their review(s) and request an additional review. Repeat until no further changes are requested. Reviewers should not merge any pull requests of the team member that they are reviewing.

7. Merge the pull request into master.
