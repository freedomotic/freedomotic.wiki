A normal git development workflow should be used with some considerations:

1. **Always** develop on a feature branch. 
2. **Never** commit, rebase or merge changes into the master. Your forked master should just be a mirror of the official one.
3. The master must reflect the Freedomotic master, and must be pulled frequently to be up to date with latest features and bugfixes.

Failing to do the previous, will probably ends with a pull request rejected.
As a recommendation, use meaningful branches names, they are going to be public.

## How to contribute

Freedomotic follows the [fork & pull](https://help.github.com/articles/using-pull-requests) process for collecting and quality-checking contributions from the development community.

This process works as follows:

1. You can start by [forking our main git repository](https://github.com/freedomotic/freedomotic/fork). This will create a Freedomotic fork named _your-user-name/freedomotic_
2. Checkout your cloned repository by doing _git clone git@github.com:your-user-name/freedomotic.git_
3. On your cloned repository, create a branch with a meaningful name (e.g. new-feature-name).
4. In case you are working to solve one of the [known issues](http://freedomotic.myjetbrains.com/youtrack/issues), please include the issue number in the branch name (e.g. fixing-Core-413).
5. When your proposed modifications are complete, you can generate a pull request, e.g. asking to merge fixing-Core-413 into freedomotic/master.
6. Your pull request will be reviewed by the Freedomotic Team, which will accept it into the main repository or ask for revisions.

##Reference##
http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Public-Small-Project