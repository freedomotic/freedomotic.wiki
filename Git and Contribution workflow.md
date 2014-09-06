A normal git development workflow should be used with some considerations:

1. **Always** develop on a feature branch. 
2. **Never** commit, rebase or merge changes into the master. Your forked master should just be a mirror of the official one.
3. The master must reflect the Freedomotic master, and must be pulled frequently to be up to date with latest features and bugfixes.

Failing to do the previous, will probably ends with a pull request rejected.
As a recommendation, use meaningful branches names, they are going to be public

## Contributing to Freedomotic

After you have commited your changes on your github fork, you are ready to have them integrated in the freedomotic official code. To do it you have to create a pull request.

Please take a look at this tutorial to know how to create a pull request
https://help.github.com/articles/using-pull-requests

##Reference##
http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Public-Small-Project