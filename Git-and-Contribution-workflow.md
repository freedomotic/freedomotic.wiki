A normal git development workflow should be used with some considerations:

1. Always, always, always develop on a feature branch. 
2. Never, never, never commit / rebase / merge changes from a feature branch to the master.
3. The master must reflect the Freedomotic master, and must be pulled frequently and rebased TO feature branches, never from feature branch to the master.
4. Failing to do the previous, will probably ends with a pull request rejected.
5. As a recommendation, use meaningful branches names, they are going to be public

Here is a diagram which explains the standard GIT workflow that should be followed:

![Git Worklflow](http://freedomotic.com/sites/default/files/easy_gallery/medium_Freedomotic_Workflow.png)

## Contributing to Freedomotic

Please take a look at this tutorial to know how to create a pull request
https://help.github.com/articles/using-pull-requests

##Reference##
http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Public-Small-Project