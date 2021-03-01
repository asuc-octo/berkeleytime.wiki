Berkeleytime Workflow

1. Pick a __single__ issue or project to fix. 

2. Create a new branch based on origin/dev as follows:

`git fetch origin`

`git checkout origin/master -b <yourName__nameOfBranch>`

3. Do work. Commit work. Make sure you don't commit extraneous comments, files, prints, testing code, etc.

4. Push the code to your branch on github. 

5. Open a pull request on github from your branch into master.

6. Write comment detailing what you did. Try listing all the changes you have page. Whenever possible, keep the bumber of files modified in pull requests to be as small as possible. It is hard to review 10+ files of changes at once. Make multiple pull requests to keep ach one small. Make sure that each pull request does not commit broken code - the PR should not knowingly break anything on Staging.

7. Fix any merge conflicts, preferably from the terminal but from Github is also OK. Make sure either way that you test out the changes you;ve made so that nothing is broken. To merge from the terminal, do

	git fetch origin
	git checkout <yourName__nameOfBranch>
	git merge origin/master

If there are merge conflucts, just fix those, save the files. Then `git add` and `git commit` those files to finish your merge commit.

7. Press Send Pull Request.

8. People can now comment on the overall diff (Files Changed), and please correct your code if there's something wrong. DO NOT COMMENT ON THE INDIVIDUAL COMMITS.

9. Once the primary reviewer LGTMs your code, they or you can merge the branch into `master`. Note, people other than your primary reviewer can you say LGTM, or comment, but you MUST MUST MUST get LGTM from your primary reviewer before going to the next step. Its usually smart to contact your lead and ask them to review your PR.

10. Delete your branch on github and locally if you don't need it anymore. You can delete your branch on github by pressing the `Delete Branch` button on the pull request page. Or you can do:

`git push origin --delete <yourName__nameOfBranch>`

Delete your local branch:

`git branch -d <yourName__nameOfBranch>`

11. Congratulations! You have contributed to a great cause.
