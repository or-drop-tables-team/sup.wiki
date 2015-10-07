We want to do work on branches other than master. The master branch should always be stable and "shippable".

The origin repo (GitHub's copy) is called "upstream". Before creating a new branch pull the changes from upstream, your master should be up to date.

Create the branch on your local machine and switch to the new branch:

    $ git checkout -b <name_of_your_new_branch>

Do your work on that branch. You can see all branches created by using:

    $ git branch

Which will show:

    * name_of_your_new_branch
      master
      
The asterics marks your current branch. When you want to commit something in your branch, be sure to be in that branch.

When you have things done and ready for review, push the branch to our GitHub repo:

    $ git push origin <name_of_your_branch>

This will add the new branch to our project on GitHub. Once there, you can use the GitHub UI to [create a pull request](https://help.github.com/articles/creating-a-pull-request/). We can all see the diff on a pull request and have perform a code review. Once done, we can merge the code into master.

And that's the end of the short-and-sweet, but there's some more things you might run in to or want to consider.

It's possible your branch will become incompatible with master if others have committed changes since you started working. Update your branch when the branch you're based on in the official repository has changed. To do this (from your branch):

    $ git pull origin/master

That is actually shorthand for a "git fetch" followed by "git merge", which may be preferable if you have issues or just generally want to be a Git guru. [See some more here](http://stackoverflow.com/questions/20101994/git-pull-from-master-into-the-development-branch).

When we're done with a branch it can be removed. Delete a branch on your local filesystem:

    $ git branch -d <name_of_your_deleting_branch>

Then, to also delete the branch on GitHub ([could be done with the GitHub GUI just as well](https://help.github.com/articles/deleting-unused-branches)):

    $ git push origin :<name_of_your_deleting_branch>

The only difference is the : to say delete (compared to a push to update code). 

(This wiki was modified from [here](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches))
